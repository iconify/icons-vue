<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<g class="u1zbfcosm"><path class="ibq3s5bdo"/><path class="xngusmb1x"/><path class="p4z55o6jf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-unocss" /></template>
<style>
.ibq3s5bdo {
  fill: var(--svg-color--858585, #858585);
  d: path("M17 23.39a6.43 6.43 0 1 1 12.86 0a6.43 6.43 0 0 1-12.87 0");
}

.p4z55o6jf {
  fill: var(--svg-color--4d4d4d, #4d4d4d);
  d: path("M15 23.39a6.43 6.43 0 1 1-12.86 0V17.6c0-.35.29-.64.64-.64h11.58c.36 0 .65.29.65.64z");
}

.u1zbfcosm {
  stroke-width: var(--svg-stroke-width--0-13px, 0.13px);
}

.xngusmb1x {
  fill: var(--svg-color--ccc, #ccc);
  d: path("M17 8.61a6.43 6.43 0 0 1 12.86 0v5.79a.64.64 0 0 1-.64.64H17.64a.64.64 0 0 1-.65-.64z");
}

</style>
