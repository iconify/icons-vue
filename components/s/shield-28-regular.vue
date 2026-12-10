<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":28,"height":28};
const content = `<path class="bio-d-b3c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:shield-28-regular" /></template>
<style>
.bio-d-b3c {
  fill: currentColor;
  d: path("M14 26a.8.8 0 0 1-.22-.03C13.36 25.84 3.5 22.68 3.5 14V6.5c0-.39.29-.71.68-.75c.04 0 4.19-.44 9.43-3.64c.24-.15.54-.15.78 0c5.24 3.2 9.39 3.64 9.43 3.64c.38.04.68.36.68.75V14c0 8.68-9.86 11.84-10.28 11.97c-.07.02-.15.03-.22.03M5 7.15V14c0 6.9 7.59 9.95 9 10.46c1.41-.51 9-3.55 9-10.46V7.15c-1.4-.24-4.83-1.05-9-3.52C9.83 6.1 6.4 6.9 5 7.15");
}

</style>
