<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="utn98kkee"/><path class="v-mspybio"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:jacket-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.utn98kkee {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7.445 2.168A1 1 0 0 1 8 2h8a1 1 0 0 1 .555.168l3 2c.22.147.374.376.426.636l2 10a1 1 0 0 1-.738 1.166L18 16.781V21a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1v-4.219l-3.243-.811a1 1 0 0 1-.738-1.166l2-10c.052-.26.206-.489.426-.636Z");
}

.v-mspybio {
  d: path("m12 7.197l3.168-4.752a1 1 0 0 1 1.664 1.11L13 9.303V21a1 1 0 0 1-2 0V9.303L7.168 3.555a1 1 0 0 1 1.664-1.11ZM8 16a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Zm10 0a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Z");
}

</style>
