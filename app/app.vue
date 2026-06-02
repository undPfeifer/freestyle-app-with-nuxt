<template>
  <div>
    <NuxtPage />
  </div>
</template>

<style>
@layer main-defaults {
  :root {
    --bg-dark: black;

    --color-highlight-primary: #00c994;

    --border-radius-small: 8px;
    --border-radius-medium: 16px;

    --border-color-dark: #666666;
  }

  html,
  body {
    height: 100%;
    margin: 0;
    -webkit-tap-highlight-color: transparent;
  }

  * {
    box-sizing: border-box;
    padding: 0px;
    margin: 0px;
    font-family:
      system-ui,
      -apple-system,
      BlinkMacSystemFont,
      "Segoe UI",
      Roboto,
      Oxygen,
      Ubuntu,
      Cantarell,
      "Open Sans",
      "Helvetica Neue",
      sans-serif;
  }
}

@layer default-classes {
  button {
    cursor: pointer;
    margin: 12px 0px;
    padding: 12px;
  }
  .button {
    all: unset;
    padding: 12px;
  }
}
</style>
