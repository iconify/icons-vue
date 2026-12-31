<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0k3ccc3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-terminal-fill-sharp" /></template>
<style>
.d0k3ccc3n {
  fill: currentColor;
  d: path("M22 7H2V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1Zm0 2v11a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V9ZM7.707 12.293a.999.999 0 1 0-1.414 1.414L7.586 15l-1.293 1.293a.999.999 0 1 0 1.414 1.414l2-2a1 1 0 0 0 0-1.414ZM17 16h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
