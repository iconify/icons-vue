<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ff-n-g0-n"/><path class="ktw6kktnj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:border-left-duocolor-sharp" /></template>
<style>
.ff-n-g0-n {
  stroke-opacity: 0.4;
  d: path("M3 3v18");
}

.ktw6kktnj {
  d: path("M7 3h.01M12 3h.01M17 3h.01M21 3h-.01M21 7h-.01m.01 5h-.01m.01 5h-.01M7 21h.01M12 21h.01M17 21h.01M21 21h-.01M12 7h.01M7 12h.01M12 12h.01M17 12h.01M12 17h.01");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
