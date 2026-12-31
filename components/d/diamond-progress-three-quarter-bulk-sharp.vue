<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gfcx977il"/><path class="raykrab3v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-progress-three-quarter-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gfcx977il {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m17.707 17.707l-5 5a1 1 0 0 1-1.414 0l-10-10a1 1 0 0 1 0-1.414l10-10a1 1 0 0 1 1.414 0l10 10a1 1 0 0 1 0 1.414Z");
}

.raykrab3v {
  d: path("M11 11V7a1.002 1.002 0 0 1 1.707-.707l5 5a1 1 0 0 1 0 1.414l-5 5a1 1 0 0 1-1.414 0l-5-5A1 1 0 0 1 7 11Zm-1.586 2L12 15.586L15.586 12L13 9.414V12a1 1 0 0 1-1 1Z");
}

</style>
