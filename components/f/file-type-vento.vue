<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<g class="kepiejwnj"><path class="sh3p9d35z"/><path class="x1cigacmd"/><path class="l8jpuacrd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-vento" /></template>
<style>
.kepiejwnj {
  stroke-width: var(--svg-stroke-width--0-88px, 0.88px);
}

.l8jpuacrd {
  fill: var(--svg-color--navy, navy);
  d: path("m17.7 15.99l6.06 13.84h-8.65z");
}

.sh3p9d35z {
  fill: var(--svg-color--0af, #0af);
  d: path("M2.13 2.14h9.52l12.11 27.7h-8.65z");
}

.x1cigacmd {
  fill: var(--svg-color--ff0080, #ff0080);
  d: path("M20.3 2.14h9.52l-6.06 27.7h-8.65z");
}

</style>
