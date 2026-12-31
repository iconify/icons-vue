<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qgoc6pcep"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-terminal-fill" /></template>
<style>
.qgoc6pcep {
  fill: currentColor;
  d: path("M22 7H2V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3Zm0 2v9a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V9ZM7.707 12.293a.999.999 0 1 0-1.414 1.414L7.586 15l-1.293 1.293a.999.999 0 1 0 1.414 1.414l2-2a1 1 0 0 0 0-1.414ZM17 16h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
