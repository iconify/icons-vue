<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="m8d08zb1y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:door-hanger-sharp-fill" /></template>
<style>
.m8d08zb1y {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M19 8L19 22C19 22.5523 18.5523 23 18 23L6 23C5.4477 23 5 22.5523 5 22L5 14.4C5 13.9696 5.2754 13.5874 5.6838 13.4513L16.9999 9.6793L17 8C17 5.2386 14.7614 3 12 3C9.2386 3 7 5.2386 7 8L7 9L5 9L5 8C5 4.134 8.134 1 12 1C15.866 1 19 4.134 19 8ZM9 16.8L9 18.8L15 18.8L15 16.8Z");
}

</style>
