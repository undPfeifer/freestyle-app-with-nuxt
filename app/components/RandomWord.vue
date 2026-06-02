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

const syllableCount = ref("5");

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

function openSearch() {
  window.location.href = `https://www.google.com/search?q=${encodeURIComponent(activeWord.value)}`;
}
</script>

<template>
  <div class="main-word__container">
    <div class="main-word">
      <div class="active-word__ui">
        <button @click="openSearch">?</button>

        <img
          src="/assets/ui/heart-icon.png"
          alt=""
          @click="addFavoriteWord(activeWord)"
          class="button__favorite"
        />
      </div>

      <h1 ref="titleRef">{{ activeWord }}</h1>
    </div>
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
  <section class="bottom-ui">
    <div class="get-new-word__container">
      <button @click="getRandomWord">
        <img src="/assets/ui/Quasimoto.png" alt="" />
      </button>
    </div>
    <div class="syllable-ui__container">
      <button><img src="/assets/ui/icon-minus.svg" alt="" /></button>
      <button class="syllable-count">{{ syllableCount }}</button>
      <button><img src="/assets/ui/icon-plus.svg" alt="" /></button>
    </div>
  </section>
</template>

<style scoped>
* {
}

.bottom-ui {
}

.get-new-word__container {
  width: 100%;
  padding: 0px 0px;

  display: flex;
  justify-content: center;

  button {
    font-size: 20px;
    background-color: transparent;
    border: none;
    &:hover {
      transform: scale(1.05);
    }
    &:active {
      transform: scale(1);
    }
    img {
      height: 160px;
    }
  }
}

.syllable-ui__container {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: row;
  gap: 2.5rem;

  button {
    width: 62px;
    height: 62px;
    background-color: black;
    border-radius: 20px;
    border: 1px solid var(--border-color-dark);
    position: relative;
    color: white;

    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: row;

    img {
    }
  }
  .syllable-count {
    background-color: transparent;
    border: 1px solid white;
    border-radius: 1000px;
    font-size: 20px;
    font-weight: 100;
  }
}

.main-word {
  padding: 30px 0px 30px 0px;
  max-width: 80vw;
  margin: auto;
  inset: 1;
  position: relative;
  height: 200px;

  h1 {
    text-align: center;
    width: 100%;
    position: absolute;
    z-index: 0;
    bottom: 30px;
    padding-top: 2rem;
    color: white;
    font-size: 3rem;
  }
}

.randomword-history-container {
  align-content: flex-start;
  justify-content: center;
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  padding: 0rem 0rem;
  height: 130px;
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

.active-word__ui {
  display: grid;
  grid-template-columns: 1fr 1fr;
  position: absolute;
  right: 0px;
  gap: 0.5rem;

  .button__favorite {
    cursor: pointer;

    &:hover {
      transform: scale(1.05);
    }
    &:active {
      transform: scale(1);
    }
  }

  button {
    all: unset;
    text-decoration: none;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    border-radius: 20px;
    border: 1px solid white;
    height: 3rem;
    width: 3rem;

    &:hover {
      transform: scale(1.05);
    }
    &:active {
      transform: scale(1);
    }
    a {
      all: unset;
      text-decoration: none;
    }
  }
}

a {
  text-decoration: none;
  cursor: pointer;
}
</style>
