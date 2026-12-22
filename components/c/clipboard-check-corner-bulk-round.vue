<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="q8q0htq-q"/><path class="oyvmwox-g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clipboard-check-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.oyvmwox-g {
  d: path("M11 2h2a3 3 0 0 1 .001 6H11C9.343 8 8 6.658 8 5.002V5a3 3 0 0 1 3-3m6 16.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

.q8q0htq-q {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m18.875 13.875l-1.293 1.293a1 1 0 0 1-1.175.177a3.006 3.006 0 0 0-3.532 4.78l.168.168A1 1 0 0 1 12.336 22H9a5 5 0 0 1-5-5V9a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v3.53a1 1 0 0 1-.501.867a3 3 0 0 0-.624.478");
}

</style>
