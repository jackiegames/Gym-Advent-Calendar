<script setup>
import { ref } from 'vue'

const months = [
  'January', 'February', 'March', 'April', 'May', 'June',
  'July', 'August', 'September', 'October', 'November', 'December'
]
const weekdays = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']

const muscleOptions = [
  'chest', 'shoulders', 'triceps', 'biceps', 'lats', 'traps',
  'quadriceps', 'hamstrings', 'calves', 'glutes', 'abdominals'
]

// Calendar
const today = new Date()
const todayDate = today.getDate()
const year = today.getFullYear()
const month = today.getMonth()

const monthYear = `${months[month]} ${year}`
const lastDay = new Date(year, month + 1, 0).getDate()
const offset = (new Date(year, month, 1).getDay() + 6) % 7 // Monday-first
const days = [
  ...Array(offset).fill(null),
  ...Array.from({ length: lastDay }, (_, i) => i + 1)
]

// Workout 
const selectedMuscles = ref([])
const showChoice = ref(false)
const message = ref('')
const workout = ref([])
let allExercises = null

function pickExercise(muscle, tries) {
  const matches = allExercises.filter(e => e.primaryMuscles.includes(muscle))
  return matches[(todayDate + tries) % matches.length] ?? null
}

async function loadWorkout(muscles) {
  if (!allExercises) {
    const res = await fetch(
      'https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/dist/exercises.json'
    )
    allExercises = await res.json()
  }

  workout.value = muscles.map(muscle => ({
    muscle,
    tries: 0,
    exercise: pickExercise(muscle, 0)
  }))
}

function retry(index) {
  const item = workout.value[index]
  item.tries++
  item.exercise = pickExercise(item.muscle, item.tries)
}

function openDay(day) {
  workout.value = []
  showChoice.value = false
  message.value = ''

  if (day !== todayDate) {
    message.value = `Cannot open ${day}`
    return
  }
  showChoice.value = true
}

function startChosenWorkout() {
  if (!selectedMuscles.value.length) return
  showChoice.value = false
  message.value = 'Your workout for today'
  loadWorkout([...selectedMuscles.value])
}

function closePanel() {
  showChoice.value = false
  message.value = ''
  workout.value = []
}
</script>

<template>
  <div class="calendar">
    <h1>Gym Advent Calendar</h1>
    <div class="panel choice" v-if="showChoice">

      <button class="close" @click="closePanel">Close</button>

      <h4>What are you working out today?</h4>
      <form @submit.prevent="startChosenWorkout">
        <label v-for="m in muscleOptions" :key="m">
          <input type="checkbox" :value="m" v-model="selectedMuscles">
          {{ m }}
        </label>

        <button type="submit" :disabled="!selectedMuscles.length">Confirm</button>
      </form>
    </div>

    <div id="month-year">{{ monthYear }}</div>

    <div id="weekdays">
      <div v-for="name in weekdays" :key="name">{{ name }}</div>
    </div>

    <div id="days">
      <div
        v-for="(day, i) in days"
        :key="i"
        class="day"
        :class="{ today: day === todayDate, empty: !day }"
      >
        {{ day }}
        <button 
          class="open-btn" 
          :class="{ locked: day !== todayDate }" 
          v-if="day" 
          @click="openDay(day)"
          >
            Open
        </button>
      </div>
      
    </div>

    <div class="panel items" v-if="message || workout.length">
      <button class="close" @click="closePanel">Close</button>

      <p>{{ message }}</p>

      <div class="workout-des" v-for="(item, i) in workout" :key="item.muscle">
        <h3>{{ item.muscle }}</h3>

        <template v-if="item.exercise">
          <h4>{{ item.exercise.name }}</h4>
          <img
            :src="`https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/exercises/${item.exercise.images[0]}`"
            :alt="item.exercise.name"
            width="200"
          />
          <ol>
            <li v-for="(step, j) in item.exercise.instructions" :key="j">{{ step }}</li>
          </ol>
        </template>

        <div v-else>No exercise found</div>
        <button @click="retry(i)">Retry</button>
      </div>
    </div>
  </div>
</template>

<style scoped>

.calendar {
  text-align: center;
  color: var(--text);
  position: relative;
  background-color: var(--background);

  max-width: 800px;
  margin: 0 auto;
}

#weekdays, #days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  margin-bottom: 20px;
}

#weekdays {
  font-weight: bold;
}

#month-year{
  color:var(--border-hover);
  font-weight: 600;
  font-size: 20px;
  margin-bottom: 20px;

}

#days{
  gap:10px;
}
.day {
  display: flex;
  flex-direction: column;
  align-items: center;
  border: 1px solid var(--border);
 
  border-radius: 15px;
  font-size: 20px;
  padding: 12px 4px;
  transition: 0.25s ease;
}

.day:not(.empty):hover{
  box-shadow: 0 0 10px 1px var(--border-hover);
}

.day.empty{
  border-color:transparent;
}

.today {
  font-weight: 600;
  color: var(--border-hover);
}

.open-btn.locked {
  background-color: var(--border);
  color: var(--text);
}

/* Shared look for both floating panels */
.panel {
  position: absolute;
  top: 55%;
  left: 50%;
  transform: translate(-50%, -50%);
  padding: 20px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.9);
  color: white;
  z-index: 1;
}

.items {
  width: min(90%, 500px);
  max-height: 80vh;
  overflow-y: auto;
}

.choice {
  width: 60%;
}

.choice label {
  display: block;
  text-transform: capitalize; /* shows "Chest" while the value stays "chest" for the api*/
}



.workout-des h3 {
  text-transform: capitalize;
}

.close {
  position: absolute;
  top: 8px;
  right: 8px;
}

.open-btn{
  display: block;
  margin-top: 20px;
  background-color: var(--button-color);
  color: var(--text);

  width: 100%;
  max-width: 60px;
  border: 0;
  border-radius: 10px;
  padding: 5px;
  font-weight: 600;
  cursor: pointer;

}

.open-btn:focus-visible{
  outline: 2px solid var(--border-hover);
  outline-offset:2px;
}

  input[type="checkbox"] {
    appearance: none;
    width: 22px;
    height: 22px;
    border: 2px solid #3A4060;
    border-radius: 6px;
    
    background: transparent;
    display: inline-grid;
    place-content: center;
    vertical-align: middle;
    margin-right: 8px;
    cursor: pointer;
    transition: 0.15s ease;
    
  }

  input[type="checkbox"]::before {
    content: "";
    width: 12px;
    height: 12px;
    background: #fff;
    clip-path: polygon(14% 44%, 0 65%, 50% 100%, 100% 16%, 80% 0%, 43% 62%);  /* tick shape */
    transform: scale(0);
    transition: 0.15s ease;
  }

  input[type="checkbox"]:checked {
    background: #23805A;
    border-color: #23805A;
  }

  input[type="checkbox"]:checked::before {
    transform: scale(1);
  }

  input[type="checkbox"]:focus-visible {
    outline: 2px solid #F5C542;
    outline-offset: 2px;
  }
</style>