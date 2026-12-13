<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<g class="s53vmbcgz"><path class="aodvbqzzo"/><path class="hok9q_1ca"/><path class="ya_abzbiw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-light-npmpackagejsonlint" /></template>
<style>
.aodvbqzzo {
  stroke: var(--svg-color--194769, #194769);
  stroke-width: var(--svg-stroke-width--2-15px, 2.15px);
  d: path("M16 3.08L27.49 9.3v12.92L16 28.92l-11.49-6.7V9.3z");
}

.hok9q_1ca {
  stroke: var(--svg-color--194769, #194769);
  stroke-width: var(--svg-stroke-width--2-15px, 2.15px);
  d: path("M4.51 9.3L16 15.52L27.49 9.3M16 15.52v13.4");
}

.s53vmbcgz {
  fill: none;
  stroke-linejoin: round;
}

.ya_abzbiw {
  stroke: var(--svg-color--f2855e, #f2855e);
  stroke-width: var(--svg-stroke-width--2-87px, 2.87px);
  d: path("m10.26 6.19l11.48 6.22v6.46");
}

</style>
