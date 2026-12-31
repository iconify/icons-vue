<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dc12_ccbs"/><path class="d6mhgrrtv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:network-user-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d6mhgrrtv {
  d: path("M13 12v3h6a1 1 0 0 1 1 1v2.267a2.001 2.001 0 1 1-2 0V17h-5v1.267a2.001 2.001 0 1 1-2 0V17H6v1.267a2.001 2.001 0 1 1-2 0V16a1 1 0 0 1 1-1h6v-3a1 1 0 0 1 2 0");
}

.dc12_ccbs {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0m7 8H8a1 1 0 0 1-1-1c0-1.078.822-1.857 1.724-2.309C9.725 9.191 10.889 9 12 9c1.478 0 3.445.39 4.449 1.576c.34.401.551.894.551 1.424a1 1 0 0 1-1 1");
}

</style>
