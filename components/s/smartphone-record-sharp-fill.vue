<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="jk0zim19e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:smartphone-record-sharp-fill" /></template>
<style>
.jk0zim19e {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M5 1L19 1C19.5523 1 20 1.4477 20 2L20 11L8 11L8 23L5 23C4.4477 23 4 22.5523 4 22L4 2C4 1.4477 4.4477 1 5 1ZM9.5 5L9.5 7L14.5 7L14.5 5L9.5 5ZM15 13C17.7614 13 20 15.2386 20 18C20 20.7614 17.7614 23 15 23C12.2386 23 10 20.7614 10 18C10 15.2386 12.2386 13 15 13ZM15 16.5C14.1716 16.5 13.5 17.1716 13.5 18C13.5 18.8284 14.1716 19.5 15 19.5C15.8284 19.5 16.5 18.8284 16.5 18C16.5 17.1716 15.8284 16.5 15 16.5Z");
}

</style>
