<template>
  <div class="drawer-head-wrapper">
    <div class="drawer-head-container">
      <div class="content">
        <CopyButton target="#notes-textarea" />
        <textarea name="" class="title">de Sardellesong</textarea>
        <textarea name="" id="notes-textarea">
De Marco hett siebe Sardelle
ih sim Arschwelle.
"Das verstosst geg d Bar-Regle",
hett de Chellner gseit,
"DAS EI HAN ICH NED SELBER GLEIT!",
hett de Marco de Blame schnell verteilt
und mitem Finger uf de Gast rechts vom Chellner zeigt.
De Gast hett das no vehement verneint,
werend im Tumult, de Marco, schnell, in Eil,
sich selber z helfe weiss,
und di ihgleite Fisch
ihguebt ihfuehrt.
imne moment vo ihsicht und fascht scho Mönch-artige Akzeptanz, 
hett de Chellner verschmitzt grinst, 
wo er bemerkt hett, mit wellre Pauseplatz-List de Marco in gnüsslet hett.
Er hett nur gseit "dasmal gends ufs Huus" 
und em Marco no es Küssli geh. 

The End.👨🏻‍❤️‍💋‍👨🏿      </textarea
        >
      </div>
    </div>
    <div class="drawer-head-grabbler">
      <img src="/assets/ui/handle-icon-white.png" alt="" class="handle-icon" />
    </div>
  </div>
</template>

<script setup>
import { onMounted } from "vue";

onMounted(() => {
  const drawerHead = document.querySelector(".drawer-head-grabbler");
  const drawerHeadContainer = document.querySelector(".drawer-head-container");

  let isDragging = false;
  let mousePositionYStart;
  const maxHeight = window.innerHeight * 0.8;

  drawerHead.addEventListener("mousedown", (e) => {
    isDragging = true;
    mousePositionYStart = e.clientY;
  });

  document.body.addEventListener("mousemove", (e) => {
    if (!isDragging) return;
    const maxHeight = window.innerHeight * 0.8;
    const mousePositionYProgress = e.clientY - mousePositionYStart;
    let newHeight = mousePositionYStart + mousePositionYProgress;
    newHeight = Math.min(newHeight, maxHeight);
    drawerHeadContainer.style.height = `${newHeight}px`;
  });

  document.addEventListener("mouseup", () => {
    isDragging = false;
  });

  drawerHead.addEventListener("touchstart", (e) => {
    isDragging = true;
    mousePositionYStart = e.touches[0].clientY;
  });

  document.body.addEventListener(
    "touchmove",
    (e) => {
      if (!isDragging) return;
      e.preventDefault();
      const mousePositionYProgress = e.touches[0].clientY - mousePositionYStart;
      let newHeight = mousePositionYStart + mousePositionYProgress;
      newHeight = Math.min(newHeight, maxHeight);
      drawerHeadContainer.style.height = `${newHeight}px`;
    },
    { passive: false },
  );

  document.addEventListener("touchend", () => {
    isDragging = false;
  });
});
</script>
<style>
@layer main-defaults {
  body {
    padding: 60px 20px;
    background-image: url("/img/Mobile-bg.jpg");
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
  }
}
</style>

<style scoped>
@layer component-drawer-head {
  .drawer-head-wrapper {
    position: relative;
    padding: 0px;
    position: fixed;
    top: 0px;
    left: 0px;
    width: 100%;
  }

  .drawer-head-grabbler {
    cursor: pointer;
    position: relative;
    bottom: 0px; /* sits just below the drawer */
    left: 50%;

    transform: translateX(-50%);
    width: 60px;
    height: 44px;
    background-color: var(--bg-dark);
    border-radius: 0px 0px var(--border-radius-medium)
      var(--border-radius-medium);

    .handle-icon {
      pointer-events: none;
      height: 100%;
      width: 100%;
    }
  }

  .drawer-head-container {
    background-color: var(--bg-dark);

    padding: 5px 0px;
    height: 0px;
    width: 100%;
    cursor: pointer;

    overflow: hidden;

    border-radius: 0px 0px var(--border-radius-medium)
      var(--border-radius-medium);

    .grabbler {
      height: 50px;
      width: 20px;
      background-color: rgb(0, 195, 255);
      position: absolute;
      bottom: 0px;
      left: 50%;
    }

    .content {
      position: relative;
      padding: 40px 20px;
      overflow: scroll;
      height: 100%;

      textarea.title {
        font-size: 40px;
        height: fit-content;

        display: block;
        width: 100%;
      }

      textarea {
        all: unset;
        background-color: transparent;
        color: white;
        font-size: 20px;
        line-height: 1.5;
      }
    }
  }

  body {
    background-color: aliceblue;
    min-height: 100vh;
  }

  #notes-textarea {
    width: 100%;
    height: 100%;
  }
}

@layer word-ui {
  .main-word {
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 40px 0px;

    h1 {
      color: white !important;
      font-size: 52px;
    }
  }
}
</style>
