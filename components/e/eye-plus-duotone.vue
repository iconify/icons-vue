<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="oe-b2sr4m"/><path class="olfib4fzh"/><path class="yrxuhgb1c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:eye-plus-duotone" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.oe-b2sr4m {
  stroke-opacity: 0.4;
  d: path("M12 18C7.206 18 3.0523 14.6771 2 10C3.0523 5.3229 7.206 2 12 2C16.794 2 20.9477 5.3229 22 10C21.8427 10.6991 21.6161 11.368 21.3285 12");
}

.olfib4fzh {
  fill: currentColor;
  d: path("M16 10C16 12.2091 14.2091 14 12 14C9.7909 14 8 12.2091 8 10C8 7.7909 9.7909 6 12 6C14.2091 6 16 7.7909 16 10Z");
  stroke: none;
}

.yrxuhgb1c {
  d: path("M19 16L19 22M16 19L22 19");
}

</style>
