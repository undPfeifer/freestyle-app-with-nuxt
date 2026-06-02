<template>
  <button @click="copyToClipboard" class="button">
    {{ copied ? copiedText : buttonText }}
  </button>
</template>

<script setup>
import { ref } from "vue";

const props = defineProps({
  target: {
    type: String,
    required: true,
  },
  buttonText: {
    type: String,
    default: "Copy",
  },
  copiedText: {
    type: String,
    default: "Copied!",
  },
});

const copied = ref(false);

const copyToClipboard = async () => {
  try {
    const element = document.querySelector(props.target);

    if (!element) {
      console.error(`Element not found: ${props.target}`);
      return;
    }

    const text = element.value ?? element.textContent ?? "";

    await navigator.clipboard.writeText(text);

    copied.value = true;

    setTimeout(() => {
      copied.value = false;
    }, 1500);
  } catch (error) {
    console.error("Copy failed:", error);
  }
};
</script>

<style scoped>
button {
  background-color: white;
  z-index: 1000;
  position: absolute;
  top: 20px;
  right: 20px;
}
</style>
