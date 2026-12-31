<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ijhmspbni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clipboard-close-corner-fill" /></template>
<style>
.ijhmspbni {
  fill: currentColor;
  d: path("M10 2h4a2 2 0 0 1 2 2h1a3 3 0 0 1 3 3v5a1 1 0 0 1-1 1h-2.991A2.985 2.985 0 0 0 13 16.009v3.995c-.002.251.029.504.09.747A1 1 0 0 1 12.121 22H7a3 3 0 0 1-3-3V7a3 3 0 0 1 3-3h1a2 2 0 0 1 2-2m4 2h-4v2h4Zm2.707 11.293L18 16.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 18l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 19.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 18l-1.293-1.293a.999.999 0 1 1 1.414-1.414");
}

</style>
