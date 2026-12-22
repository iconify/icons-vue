<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yk68als0h"/><path class="lu_kx5bpn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-help-corner-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.lu_kx5bpn {
  d: path("M15.236 14.832A3 3 0 1 1 18 19a1 1 0 0 1 0-2a1.001 1.001 0 0 0 .707-1.707a1 1 0 0 0-1.094-.215A.99.99 0 0 0 17 16a1 1 0 0 1-2 0a3 3 0 0 1 .236-1.168M18.01 20a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

.yk68als0h {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m13.21 17.116l.923 2.309a1 1 0 0 1-.222 1.078l-.204.204A1 1 0 0 1 13 21H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3v4.337a1 1 0 0 1-1.332.943a5 5 0 0 0-6.278 2.77a4.8 4.8 0 0 0-.39 1.884c0 .424.048.782.208 1.178Z");
}

</style>
