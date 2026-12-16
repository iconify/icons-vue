<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vt7xclp4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:portrait-sharp-fill" /></template>
<style>
.vt7xclp4n {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M4 2C4 1.4477 4.4477 1 5 1L19 1C19.5523 1 20 1.4477 20 2L20 22C20 22.5523 19.5523 23 19 23L5 23C4.4477 23 4 22.5523 4 22L4 2ZM12 7C10.3431 7 9 8.3431 9 10C9 11.6569 10.3431 13 12 13C13.6569 13 15 11.6569 15 10C15 8.3431 13.6569 7 12 7ZM7 21L17 21L17 20C17 17.2386 14.7614 15 12 15C9.2386 15 7 17.2386 7 20L7 21Z");
}

</style>
