<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="fnczy_bro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-drop-cap-20-filled" /></template>
<style>
.fnczy_bro {
  fill: currentColor;
  d: path("M16.25 15a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1 0-1.5zM7.5 3a.75.75 0 0 1 .692.462l3.75 9a.75.75 0 0 1-1.384.576L9.5 10.5h-4l-1.058 2.538a.75.75 0 0 1-1.384-.576l3.75-9A.75.75 0 0 1 7.5 3m8.75 8a.75.75 0 0 1 0 1.5h-2a.75.75 0 0 1 0-1.5zM6.125 9h2.75L7.5 5.7zM16.25 7.5a.75.75 0 0 1 0 1.5h-2a.75.75 0 0 1 0-1.5zm0-3.5a.75.75 0 0 1 0 1.5h-2a.75.75 0 0 1 0-1.5z");
}

</style>
