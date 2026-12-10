<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lyya7y58v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:document-theme-24-regular" /></template>
<style>
.lyya7y58v {
  fill: currentColor;
  d: path("M17.75 2A2.25 2.25 0 0 1 20 4.25v15.5A2.25 2.25 0 0 1 17.75 22H6.25A2.25 2.25 0 0 1 4 19.75V4.25A2.25 2.25 0 0 1 6.25 2zM6.25 3.5a.75.75 0 0 0-.75.75v15.5c0 .414.336.75.75.75h11.5a.75.75 0 0 0 .75-.75V4.25a.75.75 0 0 0-.75-.75zM8.5 17a.5.5 0 0 1 .5.5v1a.5.5 0 0 1-.5.5h-1a.5.5 0 0 1-.5-.5v-1a.5.5 0 0 1 .5-.5zm4 0a.5.5 0 0 1 .5.5v1a.5.5 0 0 1-.5.5h-1a.5.5 0 0 1-.5-.5v-1a.5.5 0 0 1 .5-.5zm4 0a.5.5 0 0 1 .5.5v1a.5.5 0 0 1-.5.5h-1a.5.5 0 0 1-.5-.5v-1a.5.5 0 0 1 .5-.5zM12 5.5a.75.75 0 0 1 .679.432l3.75 8a.75.75 0 1 1-1.358.636l-.97-2.068H9.899l-.97 2.068a.75.75 0 1 1-1.357-.636l3.75-8l.053-.094A.75.75 0 0 1 12 5.5M10.602 11h2.796L12 8.016z");
}

</style>
