<script setup>
import { createClient } from "@supabase/supabase-js";
import fitty from "fitty";

const supabaseUrl = "https://kifdamniffzvjqrioqic.supabase.co";
const supabaseKey =
  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImtpZmRhbW5pZmZ6dmpxcmlvcWljIiwicm9sZSI6ImFub24iLCJpYXQiOjE3MzM4NTQ5NTgsImV4cCI6MjA0OTQzMDk1OH0.v4_-ZDTWMgFpClLf7aEXO3KpqDfTjNFWuoFT4fijQIA";

const supabase = createClient(supabaseUrl, supabaseKey);

async function addFavoriteWord(word) {
  const { data, error } = await supabase
    .from("marco_fav_words")
    .insert([{ name: word }]);

  if (error) {
    console.error("Error inserting word:", error);
  } else {
    console.log("Inserted word:", data);
  }
}

const favoriteWords = ref([]);

async function getFavoriteWords() {
  const { data, error } = await supabase.from("marco_fav_words").select("name");

  if (error) {
    console.error("Error fetching words:", error);
    return;
  }

  favoriteWords.value = data.map((row) => row.name);
}

const wordHistory = ref([]);
const fiveSyllableList = ref([]);
const activeWord = ref("");

const higlightedWord = ref("");

const titleRef = ref(null);

function applyFitty() {
  if (!titleRef.value) return;
  fitty(titleRef.value, {
    minSize: 10,
    maxSize: 200,
  });
}

function getRandomWord() {
  const randomIndex = Math.floor(Math.random() * fiveSyllableList.value.length);

  activeWord.value = fiveSyllableList.value[randomIndex];
  wordHistory.value.unshift(activeWord.value);

  nextTick(() => {
    applyFitty(); // re-run after DOM update
  });
}

onMounted(async () => {
  fiveSyllableList.value = await $fetch("/words/german_5_syllable_words.json");

  await nextTick();
  getRandomWord();
});

function setActive(e) {
  activeWord.value = e;
  higlightedWord.value = e;
}
</script>

<template>
  <div class="main-word">
    <img
      src="/assets/ui/heart-icon.png"
      alt=""
      @click="addFavoriteWord(activeWord)"
      class="button__favorite"
    />
    <h1 ref="titleRef">{{ activeWord }}</h1>
  </div>

  <div class="randomword-history-container">
    <h3
      v-for="word in wordHistory"
      :key="word"
      @click="setActive(word)"
      :class="{ highlight: higlightedWord === word }"
    >
      {{ word }}
    </h3>
  </div>

  <button @click="getRandomWord">new</button>
</template>

<style scoped>
.main-word {
  padding: 80px 0px 30px 0px;
}

h1 {
  color: white;
  font-size: 3rem;
  height: 70px;
}

.randomword-history-container {
  align-content: flex-start;
  justify-content: center;
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  padding: 1rem 0rem;
  height: 25vh;
  overflow: scroll;

  h3 {
    padding: 8px 12px;
    border: 1px solid var(--border-color-dark);
    background-color: black;
    border-radius: var(--border-radius-small);
    color: white;
    font-weight: 200;
    height: fit-content;
  }
  .highlight {
    background-color: var(--color-highlight-primary);
    color: black;
  }
}

.button__favorite {
  cursor: pointer;

  &:hover {
    transform: scale(1.05);
  }
  &:active {
    transform: scale(1);
  }
}
</style>
