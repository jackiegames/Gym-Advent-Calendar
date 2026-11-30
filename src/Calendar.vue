<script setup>
  import { ref, computed } from 'vue'

    const months = [
      'January', 'February', 'March', 'April', 'May', 'June', 
      'July', 'August', 'September', 'October', 'November', 'December'
    ]

    const weekdays = [
      'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'
    ]

    const dayNames = [
      'Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'
    ]

    const split = [
      'Upper', 'Lower'
    ]


    const currentDate = ref(new Date())
    const today = new Date()

    const monthYear = computed(() => {
      return `${months[currentDate.value.getMonth()]} ${currentDate.value.getFullYear()}`
    })

    const days = computed(() => {
      const year = currentDate.value.getFullYear()
      const month = currentDate.value.getMonth()
       const lastDay = new Date(year, month + 1, 0).getDate()
       const offset = (new Date(year, month, 1).getDay() + 6) % 7
      return[
        ...Array(offset).fill(null),
        ...Array.from({ length: lastDay }, (_, i) => i + 1)
      ]
      
    })

    function isToday(day){
      return (
        day === today.getDate() &&
        currentDate.value.getMonth() === today.getMonth() &&
        currentDate.value.getFullYear() === today.getFullYear()
      )
    }
    const items = ref([])
    const exercise = ref(null)
    let allExercises = null

    let currentMuscle = null
    let currentDay = null
    let attempt = 0

    async function getExercise(muscle, day, tries = 0){
      currentMuscle = muscle
      currentDay = day
      attempt = tries
      if(!allExercises){
        const res = await fetch(
          'https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/dist/exercises.json'
        )
        allExercises = await res.json()
      }
      
      const matches = allExercises.filter(e => e.primaryMuscles.includes(muscle))
      exercise.value = matches[(day + tries) % matches.length] ?? null   
    
    }

    function retry(){
      getExercise(currentMuscle, currentDay, attempt+1)
    }


    function getWeekday(day){
      const d = currentDate.value
      return new Date(d.getFullYear(), d.getMonth(), day).getDay()
    }

    function random(day) {
      let text
      const name = dayNames[getWeekday(day)]
      exercise.value = null
      if(!isToday(day)){
        text = `Cannot open ${day}`
      }

      else{
        switch(getWeekday(day)){
        case 1:
            text = `${name}, ${day} is an upper day`
            getExercise('chest', day)
            break

        case 2:
            text = `${name}, ${day} is a lower day`
            break

        case 3:
            text = `${name}, ${day} is a rest day`
            break

        case 4:
            text = `${name}, ${day} is an upper day`
            break

        case 5:
            text = `${name}, ${day} is a lower day`
            break

        case 6:
            text = `${name}, ${day} is a cardio day`
            break

        case 0:
            text = `${name}, ${day} is a cardio day`
            break

        default:
            text = `Day ${day} opened`
        }
      }
      
      if(!items.value.includes(text)) items.value.push(text)

    }
      
</script>

<template>
      <div id="month-year"> {{ monthYear }}</div>

      <div id="weekdays">
        <div v-for="name in weekdays" :key="name">{{ name }}</div>
      </div>
      <div id="days">
        <div 
          v-for="(day, i) in days" 
          :key="i" 
          class="day"
          :class="{ today: day && isToday(day), empty: !day }"
        >
          <button v-if="day" @click="random(day)">Open</button>
          {{ day }}

        </div>
      </div>

      <div class="items">
        <div v-for="(item, i) in items" :key="i">{{ item }}</div>
        <div class="workout-video"></div>
        <div class="workout-des" v-if="exercise">
          <h3>{{ exercise.name }}</h3>

          <img
            :src="`https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/exercises/${exercise.images[0]}`"
            :alt="exercise.name"
            width="200" 
          />

          <ol>
            <li v-for="(step, i) in exercise.instructions" :key="i">{{ step }}</li>
          </ol>
          <button @click="retry">Retry</button>

          </div>
      </div>
      
</template>

<style scoped>

    #weekdays, #days{
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
    }

    #weekdays{
      font-weight: bold;
    }

    .day{
      border: 1px solid black;
      padding: 20px;
    }

    .day.empty{
      border: none;
    }

    .today{
      color: red;
    }


</style>
