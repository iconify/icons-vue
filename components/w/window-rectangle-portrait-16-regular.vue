<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="sst2ljbga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:window-rectangle-portrait-16-regular" /></template>
<style>
.sst2ljbga {
  fill: currentColor;
  d: path("M11.5 1A2.5 2.5 0 0 1 14 3.5v9a2.5 2.5 0 0 1-2.5 2.5h-5a2.5 2.5 0 0 1-2.45-2h1.037c.206.582.76 1 1.413 1h5a1.5 1.5 0 0 0 1.5-1.5v-9A1.5 1.5 0 0 0 11.5 2h-5A1.5 1.5 0 0 0 5 3.5V4H4v-.5A2.5 2.5 0 0 1 6.5 1zm-5 4A1.5 1.5 0 0 1 8 6.5v4A1.5 1.5 0 0 1 6.5 12h-4A1.5 1.5 0 0 1 1 10.5v-4A1.5 1.5 0 0 1 2.5 5zM2 10.5a.5.5 0 0 0 .5.5h4a.5.5 0 0 0 .5-.5V8H2zM2.5 6a.5.5 0 0 0-.5.5V7h5v-.5a.5.5 0 0 0-.5-.5z");
}

</style>
