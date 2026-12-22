<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b_gvybc_c"/><path class="l27tmeluh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-check-corner-bulk-round" /></template>
<style>
.b_gvybc_c {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m3.106 7.553l1-2C4.847 4.072 6.31 3.001 8 3h8c1.69.001 3.153 1.072 3.894 2.552l1 2.001c.07.139.106.292.106.447v4.122a1 1 0 0 1-.75.968a2.96 2.96 0 0 0-1.375.785l-1.293 1.293a1 1 0 0 1-1.175.177a3.005 3.005 0 0 0-4.01 4.156A1 1 0 0 1 11.53 21H8a5 5 0 0 1-5-5V8c0-.155.036-.308.106-.447");
}

.cuyn6tgcc {
  fill: currentColor;
}

.l27tmeluh {
  d: path("M4 7h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2m13 11.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

</style>
