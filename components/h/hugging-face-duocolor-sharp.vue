<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="epg06sbfa"/><path class="hwhcwzbiw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hugging-face-duocolor-sharp" /></template>
<style>
.epg06sbfa {
  stroke-opacity: 0.4;
  d: path("m3.548 18.193l2.1 2.2c1.657 1.736 4.261-.75 2.604-2.486l-2.1-2.2c-1.657-1.736-4.261.75-2.604 2.486m14.3-2.486l-2.1 2.2c-1.657 1.736.947 4.222 2.604 2.486l2.1-2.2c1.657-1.736-.947-4.222-2.604-2.486");
}

.hwhcwzbiw {
  d: path("M4.088 12.182a8 8 0 1 1 15.824 0M8 9c0-2 2.5-2 2.5 0m3 0c0-2 2.5-2 2.5 0m-7 3h6c0 2.5-1.3 4-3 4s-3-1.5-3-4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
