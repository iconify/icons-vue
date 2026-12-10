<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l7u4bwbug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:book-open-text-24-filled" /></template>
<style>
.l7u4bwbug {
  fill: currentColor;
  d: path("M10 4c.768 0 1.47.289 2 .764A3 3 0 0 1 14 4h6a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2h-6c-.768 0-1.47-.289-2-.764A3 3 0 0 1 10 20H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2zM4 18h6a1 1 0 0 0 1-1V7a1 1 0 0 0-1-1H4zM14 6a1 1 0 0 0-1 1v10a1 1 0 0 0 1 1h6V6zm-5.5 7a1 1 0 1 1 0 2h-2a1 1 0 1 1 0-2zm9 0a1 1 0 1 1 0 2h-2a1 1 0 1 1 0-2zm-9-4a1 1 0 0 1 0 2h-2a1 1 0 1 1 0-2zm9 0a1 1 0 1 1 0 2h-2a1 1 0 1 1 0-2z");
}

</style>
