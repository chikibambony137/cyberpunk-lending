<template>
  <header class="header">
    <div class="header__container">
      <a href="#" class="header__logo">
        <img
          src="../assets/Cyberpunk_2077_logo 1.svg"
          alt="Cyberpunk_2077_logo"
        />
      </a>
      <links class="header__links"></links>
    </div>
  </header>
</template>

<script>
import links from "./links.vue";
export default {
  components: { links },
};
</script>

<style scoped>
.header {
  width: 100%;
  max-height: 300px;
}

.header__container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 0 auto;

  width: 80vw;
  max-width: 1352px;
  height: 100%;

  padding: 20px 0 20px 0;
}
</style>
