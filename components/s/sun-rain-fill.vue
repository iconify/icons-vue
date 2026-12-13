<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ftmp9zj8o"/><path class="hq3lhdtzh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:sun-rain-fill" /></template>
<style>
.ftmp9zj8o {
  fill: currentColor;
  d: path("M12 6.5C15.0376 6.5 17.5 8.9628 17.5 12C17.5 12.5523 17.0523 13 16.5 13L7.5 13C6.9477 13 6.5 12.5523 6.5 12C6.5 8.9628 8.9624 6.5 12 6.5Z");
  stroke: none;
}

.hq3lhdtzh {
  d: path("M2 12H3.5M20.5 12H22M4.9289 4.929L5.9896 5.99M19.0711 4.929L18.0104 5.99M12 3.5V2M4 16H20M7 20L6 22M12 20L11 22M17 20L16 22");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
