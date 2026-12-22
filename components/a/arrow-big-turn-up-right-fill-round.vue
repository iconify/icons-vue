<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b05u_acyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-big-turn-up-right-fill-round" /></template>
<style>
.b05u_acyv {
  fill: currentColor;
  d: path("M12 6V5c0-.898.572-1.928 1.521-2.089a1.34 1.34 0 0 1 1.186.382l6 6a2.414 2.414 0 0 1 0 3.414l-6 6a1.36 1.36 0 0 1-1.186.382C12.572 18.928 12 17.898 12 17v-1a.997.997 0 0 0-1-1c-1.381.001-2.748 1.163-3.668 2.082q-1.555 1.555-3.5 4.473a1 1 0 0 1-1.824-.679c.232-1.858.529-3.714.992-5.529c.381-1.494.875-2.981 1.626-4.333C6.018 8.51 8.071 7.001 11 7a.997.997 0 0 0 1-1");
}

</style>
