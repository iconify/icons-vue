<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="els1mxb2x"/><path class="whv0dimcg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-vlang" /></template>
<style>
.els1mxb2x {
  fill: var(--svg-color--536b8a, #536b8a);
  d: path("M20.4 28.93L29.78 2.9a.5.5 0 0 0-.56-.72l-7.36.7a1.4 1.4 0 0 0-1.13.9l-8.66 24.87a.56.56 0 0 0 .57.8h7.16a.7.7 0 0 0 .57-.4Z");
}

.whv0dimcg {
  fill: var(--svg-color--5d87bf, #5d87bf);
  d: path("m2.8 2.18l7.35.71a1.5 1.5 0 0 1 1.13.9l8.84 25.26a.28.28 0 0 1-.28.4h-7.21a1.3 1.3 0 0 1-1.14-.8L2.23 2.9a.5.5 0 0 1 .56-.72");
}

</style>
