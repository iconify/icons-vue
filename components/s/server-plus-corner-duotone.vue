<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="rs7-x5vvr"/><path class="z3axm23xt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-plus-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.rs7-x5vvr {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 6v2a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2M5 20a2 2 0 0 1-2-2v-2a2 2 0 0 1 2-2h7.144v.353q0 .115.02.228a1 1 0 0 1-.22.828a4.01 4.01 0 0 0-.817 3.611V20Z");
}

.z3axm23xt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h7a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2zm-.873 16H5a2 2 0 0 1-2-2v-2a2 2 0 0 1 2-2h7.144M7 7zm0 10zm8 1h6m-3-3v6");
}

</style>
