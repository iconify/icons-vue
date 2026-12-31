<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ziqid4brg"/><path class="ojy9uebke"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hanger-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ojy9uebke {
  d: path("M8 7a3.998 3.998 0 0 1 6-3.464A4 4 0 0 1 16 7c0 .744-.222 1.464-.657 2.069c-.334.463-.767.836-1.203 1.199c-.573.478-1.14.905-1.14 1.732a1 1 0 0 1-2 0c0-.744.222-1.464.657-2.069c.334-.463.767-.836 1.203-1.199c.649-.541 1.224-.984 1.13-1.934a1.997 1.997 0 0 0-2.757-1.645A2 2 0 0 0 10 7a1 1 0 0 1-2 0");
}

.ziqid4brg {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.664 11.253l9 8A.998.998 0 0 1 21 21H3a.998.998 0 0 1-.664-1.747l9-8a1 1 0 0 1 1.328 0");
}

</style>
