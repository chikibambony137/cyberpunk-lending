<template>
  <div class="main">
    <div class="page page--first-page">
      <Header />
      <div class="page__content">
        <learnMore class="page__learn-more"></learnMore>
      </div>
    </div>

    <div class="page page--second-page"></div>

    <div class="page page--third-page"></div>
  </div>
</template>

<script>
import Header from "./components/Header.vue";
import learnMore from "./components/learnMore.vue";

export default {
  components: { Header, learnMore },
};
</script>

<style scoped>
.main {
  height: 100dvh;

  overflow-y: auto;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch; /* плавный скролл на iOS */
}

.page {
  display: block;
  width: 100vw;
  height: 100%;
  max-height: 1000px;

  justify-content: center;

  scroll-snap-align: start;
}

.page__content {
  display: block;
  width: 70vw;
}

.page__learn-more {
  margin-left: 75%;
  margin-top: 25%;
}

.page--first-page {
  background-image: url('./assets/background.jpg');
  background-attachment: center;
  background-position: center;
  background-size: cover;
}

.page--second-page {
  background-color: blue;
}

.page--third-page {
  background-color: green;
}
</style>
