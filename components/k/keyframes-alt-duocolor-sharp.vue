<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="fzq6rg7ij"/><path class="j_rwgi78l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyframes-alt-duocolor-sharp" /></template>
<style>
.fzq6rg7ij {
  stroke-opacity: 0.4;
  d: path("m12 8l4 4l-4 4m6-8l4 4l-4 4");
}

.j_rwgi78l {
  d: path("m8 10l2 2l-4 4l-4-4l4-4z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
