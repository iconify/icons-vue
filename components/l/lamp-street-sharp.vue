<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h7s6f2c4y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:lamp-street-sharp" /></template>
<style>
.h7s6f2c4y {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 22L5 7.4C5 4.4177 7.4177 2 10.4 2C13.1075 2 16 2.6668 16 5M1 22L9 22M16 5L21 11L11 11ZM9 11L23 11M11.6 11L13 18L19 18L20.4 11M16 18L16 21.4");
}

</style>
