<script setup>
import { computed, ref } from 'vue'

const defaultQuestionFiles = Object.entries(
  import.meta.glob('/default/*.txt', { eager: true, query: '?raw', import: 'default' }),
)
  .map(([path, content]) => ({ name: path.split('/').pop(), content }))
  .sort((left, right) => left.name.localeCompare(right.name))

const stage = ref('upload')
const questions = ref([])
const answers = ref([])
const checkedAnswers = ref([])
const revealedAnswers = ref([])
const skippedQuestions = ref([])
const reviewQuestions = ref([])
const skipCounts = ref([])
const revealedHintLetters = ref([])
const isReviewRound = ref(false)
const currentIndex = ref(0)
const fileName = ref('')
const errorMessage = ref('')
const isReading = ref(false)
const showDefaultModal = ref(false)
const fileInput = ref(null)
const isDragging = ref(false)

const currentQuestionIndex = computed(() =>
  isReviewRound.value ? reviewQuestions.value[currentIndex.value] : currentIndex.value,
)
const activeQuestionCount = computed(() =>
  isReviewRound.value ? reviewQuestions.value.length : questions.value.length,
)
const currentQuestion = computed(() => questions.value[currentQuestionIndex.value])
const currentAnswerIsCorrect = computed(() => {
  const question = currentQuestion.value
  const answer = answers.value[currentQuestionIndex.value]
  if (!question) return false
  return question.kind === 'choice'
    ? answer === question.answer
    : question.answers.some((accepted) => normalize(answer) === normalize(accepted))
})
const isCurrentAnswerChecked = computed(() => checkedAnswers.value[currentQuestionIndex.value])
const isCurrentAnswerRevealed = computed(() => revealedAnswers.value[currentQuestionIndex.value])
const identificationHint = computed(() => {
  const question = currentQuestion.value
  if (!isReviewRound.value || question?.kind !== 'text') return ''

  const characters = Array.from(question.answers[0])
  const revealed = new Set(revealedHintLetters.value[currentQuestionIndex.value] ?? [])
  return characters.map((character, index) => {
    if (/\s/.test(character)) return '   '
    const hintCharacter = revealed.has(index) || !/[a-z0-9]/i.test(character) ? character : '_'
    return `${index > 0 && !/\s/.test(characters[index - 1]) ? ' ' : ''}${hintCharacter}`
  }).join('')
})
const correctCount = computed(() =>
  questions.value.reduce((total, question, index) => {
    const answer = answers.value[index]
    const correct = question.kind === 'choice'
      ? answer === question.answer
      : question.answers.some((accepted) => normalize(answer) === normalize(accepted))
    return total + (correct ? 1 : 0)
  }, 0),
)
const missedQuestions = computed(() =>
  questions.value.filter((question, index) => {
    const answer = answers.value[index]
    return question.kind === 'choice'
      ? answer !== question.answer
      : !question.answers.some((accepted) => normalize(answer) === normalize(accepted))
  }),
)
const progress = computed(() =>
  activeQuestionCount.value ? ((currentIndex.value + 1) / activeQuestionCount.value) * 100 : 0,
)

function normalize(value) {
  return String(value ?? '').trim().toLocaleLowerCase()
}

function parseQuestions(text) {
  const parsed = []
  const lines = text.split(/\r?\n/)

  for (let index = 0; index < lines.length; index += 1) {
    let line = lines[index].trim()
    if (!line) continue

    if (line.startsWith('[') || line.endsWith(']')) {
      if (!line.startsWith('[') || !line.endsWith(']')) {
        throw new Error(`Line ${index + 1}: check the square brackets.`)
      }
      line = line.slice(1, -1).trim()
    }

    const separator = line.indexOf('|')
    if (separator < 1 || separator === line.length - 1) {
      throw new Error(`Line ${index + 1}: use [Question | Answer].`)
    }

    const question = line.slice(0, separator).trim()
    const values = line.slice(separator + 1).split(',').map((value) => value.trim())
    if (!question || values.some((value) => !value)) {
      throw new Error(`Line ${index + 1}: question and answers can't be empty.`)
    }

    const choices = values.map((value) => {
      const match = value.match(/\s+ANSWER\s*$/i)
      return {
        text: match ? value.slice(0, match.index).trim() : value,
        correct: Boolean(match),
      }
    })
    const marked = choices.filter((choice) => choice.correct)

    if (marked.length) {
      if (marked.length !== 1 || choices.length < 2 || choices.some((choice) => !choice.text)) {
        throw new Error(`Line ${index + 1}: mark one of at least two choices with ANSWER.`)
      }
      parsed.push({
        kind: 'choice',
        question,
        choices: choices.map((choice) => choice.text),
        answer: choices.findIndex((choice) => choice.correct),
      })
    } else {
      parsed.push({ kind: 'text', question, answers: values })
    }
  }

  if (!parsed.length) throw new Error('This file has no questions.')
  return parsed
}

async function loadFile(file) {
  if (!file) return
  errorMessage.value = ''
  isReading.value = true
  try {
    const content = await file.text()
    questions.value = parseQuestions(content)
    answers.value = []
    fileName.value = file.name
  } catch (error) {
    questions.value = []
    fileName.value = ''
    errorMessage.value = error instanceof Error ? error.message : "Couldn't read this file."
  } finally {
    isReading.value = false
    if (fileInput.value) fileInput.value.value = ''
  }
}

function onFileChange(event) {
  loadFile(event.target.files?.[0])
}

function onDrop(event) {
  isDragging.value = false
  loadFile(event.dataTransfer.files?.[0])
}

function loadDefaultFile(file) {
  showDefaultModal.value = false
  errorMessage.value = ''
  try {
    questions.value = parseQuestions(file.content)
    answers.value = []
    fileName.value = file.name
  } catch (error) {
    questions.value = []
    fileName.value = ''
    const detail = error instanceof Error ? error.message : "Couldn't read this file."
    errorMessage.value = `${file.name}: ${detail}`
  }
}

function startQuiz() {
  for (let index = questions.value.length - 1; index > 0; index -= 1) {
    const randomIndex = Math.floor(Math.random() * (index + 1))
    const question = questions.value[index]
    questions.value[index] = questions.value[randomIndex]
    questions.value[randomIndex] = question
  }
  answers.value = Array(questions.value.length).fill('')
  checkedAnswers.value = Array(questions.value.length).fill(false)
  revealedAnswers.value = Array(questions.value.length).fill(false)
  skippedQuestions.value = []
  reviewQuestions.value = []
  skipCounts.value = Array(questions.value.length).fill(0)
  revealedHintLetters.value = Array.from({ length: questions.value.length }, () => [])
  isReviewRound.value = false
  currentIndex.value = 0
  stage.value = 'quiz'
}

function checkAnswer() {
  const questionIndex = currentQuestionIndex.value
  if (!String(answers.value[questionIndex] ?? '').trim()) return
  checkedAnswers.value[questionIndex] = true
}

function advanceQuestion() {
  if (currentIndex.value < activeQuestionCount.value - 1) {
    currentIndex.value += 1
  } else if (skippedQuestions.value.length) {
    reviewQuestions.value = skippedQuestions.value
    skippedQuestions.value = []
    isReviewRound.value = true
    currentIndex.value = 0
  } else {
    stage.value = 'results'
  }
}

function skipQuestion() {
  const questionIndex = currentQuestionIndex.value
  const question = questions.value[questionIndex]
  const previousSkips = skipCounts.value[questionIndex]

  if (question.kind === 'text' && previousSkips > 0) {
    const answerCharacters = Array.from(question.answers[0])
    const revealed = revealedHintLetters.value[questionIndex]
    const availablePositions = answerCharacters
      .map((character, index) => /[a-z0-9]/i.test(character) && !revealed.includes(index) ? index : -1)
      .filter((index) => index >= 0)
    if (availablePositions.length) {
      const randomIndex = Math.floor(Math.random() * availablePositions.length)
      revealedHintLetters.value[questionIndex] = [...revealed, availablePositions[randomIndex]]
    }
  }

  skipCounts.value[questionIndex] += 1
  skippedQuestions.value.push(questionIndex)
  answers.value[questionIndex] = ''
  checkedAnswers.value[questionIndex] = false
  advanceQuestion()
}

function nextQuestion() {
  const questionIndex = currentQuestionIndex.value
  if (!String(answers.value[questionIndex] ?? '').trim()) return
  if (!checkedAnswers.value[questionIndex]) {
    checkAnswer()
    return
  }
  advanceQuestion()
}

function saveMissedQuestions() {
  const content = missedQuestions.value.map((question) => {
    const answerText = question.kind === 'choice'
      ? question.choices.map((choice, index) =>
        index === question.answer ? `${choice} ANSWER` : choice,
      ).join(', ')
      : question.answers.join(', ')
    return `[${question.question} | ${answerText}]`
  }).join('\n')
  const url = URL.createObjectURL(new Blob([content], { type: 'text/plain;charset=utf-8' }))
  const link = document.createElement('a')
  link.href = url
  link.download = 'missed-questions.txt'
  document.body.append(link)
  link.click()
  link.remove()
  setTimeout(() => URL.revokeObjectURL(url), 1000)
}

function resetQuiz() {
  stage.value = 'upload'
  questions.value = []
  answers.value = []
  checkedAnswers.value = []
  revealedAnswers.value = []
  skippedQuestions.value = []
  reviewQuestions.value = []
  skipCounts.value = []
  revealedHintLetters.value = []
  isReviewRound.value = false
  currentIndex.value = 0
  fileName.value = ''
  errorMessage.value = ''
}
</script>

<template>
  <main class="page-shell" @keydown.esc.window="showDefaultModal = false">
    <header class="topbar">
      <a class="brand" href="#" aria-label="Little Quiz home" @click.prevent="resetQuiz">
        <span class="brand-mark" aria-hidden="true">q</span>
        <span>little quiz</span>
      </a>
    </header>

    <section v-if="stage === 'upload'" class="panel upload-panel">
      <h1>Ready when<br />you are.</h1>
      <p class="intro">Choose a question file to get started.</p>

      <div
        class="drop-zone"
        :class="{ 'is-dragging': isDragging, 'has-file': fileName }"
        @dragover.prevent="isDragging = true"
        @dragleave.prevent="isDragging = false"
        @drop.prevent="onDrop"
      >
        <div class="upload-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M12 16V4m0 0L7.5 8.5M12 4l4.5 4.5M5 14.5v3A2.5 2.5 0 0 0 7.5 20h9a2.5 2.5 0 0 0 2.5-2.5v-3" />
          </svg>
        </div>
        <p class="drop-title">{{ fileName || 'Drop your file here' }}</p>
        <p class="drop-subtitle">{{ fileName ? `${questions.length} questions ready` : 'or browse your device' }}</p>
        <input
          ref="fileInput"
          class="file-input"
          type="file"
          accept=".txt,.text,.csv"
          aria-label="Choose a question file"
          aria-hidden="true"
          tabindex="-1"
          @change="onFileChange"
        />
        <button class="button button-outline" :disabled="isReading" @click="fileInput?.click()">
          {{ isReading ? 'Reading…' : fileName ? 'Choose another file' : 'Choose a file' }}
        </button>
      </div>

      <p v-if="errorMessage" class="error-message" role="alert">{{ errorMessage }}</p>

      <div v-if="defaultQuestionFiles.length" class="default-source">
        <span class="default-divider">or</span>
        <button class="button button-outline" :disabled="isReading" @click="showDefaultModal = true">
          Default
        </button>
        <span class="default-file-count">
          {{ defaultQuestionFiles.length }} {{ defaultQuestionFiles.length === 1 ? 'file' : 'files' }}
        </span>
      </div>

      <button v-if="fileName" class="button button-primary start-button" @click="startQuiz">
        Start quiz <span aria-hidden="true">→</span>
      </button>
    </section>

    <section v-else-if="stage === 'quiz'" class="panel quiz-panel">
      <div class="quiz-topline">
        <button class="text-button" aria-label="Exit quiz" @click="resetQuiz">← <span>Exit</span></button>
        <span class="question-count">{{ String(currentIndex + 1).padStart(2, '0') }} <span>/</span> {{ String(activeQuestionCount).padStart(2, '0') }}</span>
      </div>
      <div class="progress-track" aria-label="Quiz progress">
        <div class="progress-fill" :style="{ width: `${progress}%` }"></div>
      </div>

      <div class="question-content">
        <div class="eyebrow"><span class="eyebrow-dot"></span> {{ isReviewRound ? 'SKIPPED QUESTION' : 'QUESTION' }} {{ String(currentIndex + 1).padStart(2, '0') }}</div>
        <h1 class="question-title">{{ currentQuestion.question }}</h1>
        <p v-if="identificationHint" class="identification-hint" aria-label="Letter hint">
          {{ identificationHint }}
        </p>

        <div v-if="currentQuestion.kind === 'choice'" class="choices">
          <label
            v-for="(choice, index) in currentQuestion.choices"
            :key="`${index}-${choice}`"
            class="choice-option"
            :class="{
              selected: answers[currentQuestionIndex] === index,
              'answer-correct': isCurrentAnswerChecked && answers[currentQuestionIndex] === index && currentAnswerIsCorrect,
              'answer-wrong': isCurrentAnswerChecked && answers[currentQuestionIndex] === index && !currentAnswerIsCorrect,
              'answer-revealed': isCurrentAnswerRevealed && index === currentQuestion.answer,
            }"
          >
            <input v-model="answers[currentQuestionIndex]" type="radio" :value="index" :name="`question-${currentQuestionIndex}`" :disabled="isCurrentAnswerChecked" />
            <span class="choice-letter">{{ String.fromCharCode(65 + index) }}</span>
            <span>{{ choice }}</span>
            <span class="choice-check" aria-hidden="true"></span>
          </label>
        </div>
        <label
          v-else
          class="answer-field"
          :class="{
            'answer-correct': isCurrentAnswerChecked && currentAnswerIsCorrect,
            'answer-wrong': isCurrentAnswerChecked && !currentAnswerIsCorrect,
          }"
        >
          <span class="sr-only">Your answer</span>
          <input
            v-model="answers[currentQuestionIndex]"
            type="text"
            autocomplete="off"
            placeholder="Type your answer…"
            :disabled="isCurrentAnswerChecked"
            @keyup.enter="nextQuestion"
          />
          <span class="answer-arrow" aria-hidden="true">↵</span>
        </label>
        <div
          v-if="isCurrentAnswerChecked"
          class="answer-feedback"
          :class="{ incorrect: !currentAnswerIsCorrect }"
          aria-live="polite"
        >
          {{ currentAnswerIsCorrect ? 'Correct!' : 'Not quite.' }}
          <span v-if="isCurrentAnswerRevealed" class="revealed-answer">
            Answer: {{ currentQuestion.kind === 'choice' ? currentQuestion.choices[currentQuestion.answer] : currentQuestion.answers.join(', ') }}
          </span>
        </div>
      </div>

      <footer class="quiz-footer">
        <span class="footer-hint">{{ isReviewRound ? 'Review skipped questions' : 'You can skip and return later' }}</span>
        <div class="quiz-footer-actions">
          <button
            v-if="!isCurrentAnswerChecked"
            class="button button-outline skip-button"
            @click="skipQuestion"
          >
            Skip <span aria-hidden="true">↷</span>
          </button>
          <button
            v-if="isCurrentAnswerChecked && !currentAnswerIsCorrect && !isCurrentAnswerRevealed"
            class="button button-outline reveal-button"
            @click="revealedAnswers[currentQuestionIndex] = true"
          >
            Reveal Answer
          </button>
          <button class="button button-primary" :disabled="!String(answers[currentQuestionIndex] ?? '').trim()" @click="nextQuestion">
            {{ !isCurrentAnswerChecked ? 'Check answer' : currentIndex === activeQuestionCount - 1 ? 'Finish quiz' : 'Next' }}
            <span aria-hidden="true">{{ isCurrentAnswerChecked ? '→' : '✓' }}</span>
          </button>
        </div>
      </footer>
    </section>

    <section v-else class="panel results-panel">
      <div class="result-orbit" aria-hidden="true">
        <svg viewBox="0 0 100 100">
          <circle class="result-ring-bg" cx="50" cy="50" r="44" />
          <circle
            class="result-ring"
            cx="50"
            cy="50"
            r="44"
            :style="{ strokeDasharray: `${questions.length ? (correctCount / questions.length) * 276.46 : 0} 276.46` }"
          />
        </svg>
        <span class="result-check">{{ Math.round((correctCount / questions.length) * 100) }}<small>%</small></span>
      </div>
      <div class="eyebrow"><span class="eyebrow-dot"></span> QUIZ COMPLETE</div>
      <h1 class="result-score">{{ correctCount }} <span>/ {{ questions.length }}</span></h1>
      <p class="result-caption">answers correct</p>
      <div class="result-actions">
        <button
          v-if="missedQuestions.length"
          class="button button-primary"
          @click="saveMissedQuestions"
        >
          Save {{ missedQuestions.length }} missed {{ missedQuestions.length === 1 ? 'question' : 'questions' }}
          <span aria-hidden="true">↓</span>
        </button>
        <p v-else class="perfect-note">All answers correct. Nicely done!</p>
        <button class="text-button restart-button" @click="resetQuiz">Start another quiz <span aria-hidden="true">→</span></button>
      </div>
    </section>

    <div
      v-if="showDefaultModal"
      class="modal-backdrop"
      role="presentation"
      @click.self="showDefaultModal = false"
    >
      <section class="default-modal" role="dialog" aria-modal="true" aria-labelledby="default-modal-title">
        <header class="modal-header">
          <div>
            <h2 id="default-modal-title">Choose a set</h2>
            <p>Select one file to load.</p>
          </div>
          <button class="modal-close" aria-label="Close" @click="showDefaultModal = false">×</button>
        </header>
        <ul class="default-file-list">
          <li v-for="file in defaultQuestionFiles" :key="file.name">
            <button class="default-file-option" @click="loadDefaultFile(file)">
              <span class="file-icon" aria-hidden="true">TXT</span>
              <span class="default-file-name">{{ file.name }}</span>
              <span class="file-arrow" aria-hidden="true">→</span>
            </button>
          </li>
        </ul>
      </section>
    </div>
  </main>
</template>
