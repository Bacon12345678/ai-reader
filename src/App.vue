<template>
  <main class="reader">
    <div v-for="(text, index) in formatedText" :key="index">
      <p class="paragraph" v-bind:class="{ preformatted: ispreformatted(text) }">{{ text }}</p>
    </div>
  </main>

</template>

<style>
body {
  margin: 0;
  background: #faf8f3;
  color: #2b2b2b;
}
</style>

<style scoped>
.reader {
  max-width: 65ch;
  margin: 0 auto;
  padding: 48px 24px;
  font: 20px/1.8 Georgia, serif;
}
.paragraph {
  margin-bottom: 24px;
}
.preformatted {
  white-space: pre-wrap;
  font-family: Consolas, monospace;
  font-size: 16px;
}
.reader ::selection {
  background: #ffe08a;
}
</style>

<script setup lang="ts">
import {ref} from 'vue'
import {onMounted} from 'vue'

const fetchBooks = async() => {
  const res = await fetch('../books/a_tale_of_two_city.txt')
  const text = await res.text()
  formatText(text)
}

const formatedText = ref()

const formatText = (txt: string) => {
  const new_txt = txt.split(/\r?\n\s*\r?\n/)

  formatedText.value = new_txt
}

const ispreformatted = (text: string) => {
  return text.startsWith('  ')
}

onMounted(async()=>{
  await fetchBooks()
})

</script>