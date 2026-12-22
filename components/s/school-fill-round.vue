<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cz1-bq40n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:school-fill-round" /></template>
<style>
.cz1-bq40n {
  fill: currentColor;
  d: path("M17 22h-2v-4a3 3 0 1 0-6 0v4H7a5 5 0 0 1-5-5v-2c.001-1.854 1.595-3.499 3-4.522v-2.86l-.553.276a1 1 0 1 1-.894-1.788l6-3a5.47 5.47 0 0 1 4.894 0l6 3a1 1 0 1 1-.894 1.788L19 7.618v2.86c1.405 1.023 2.999 2.668 3 4.522v2a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22M9.236 8.832a3 3 0 1 0 5.527 2.335a3 3 0 0 0-5.527-2.335");
}

</style>
