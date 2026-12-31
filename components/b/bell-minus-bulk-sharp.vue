<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j0vafnbls"/><path class="qqa18obri"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bell-minus-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.j0vafnbls {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M8 18H4a1 1 0 0 1-1-1v-2c0-.39.098-.773.299-1.108c.133-.222.312-.417.494-.599c.065-.066.145-.133.193-.214C4 13.057 4 13.026 4 13v-3a8 8 0 0 1 16 0v3c0 .026 0 .057.014.079c.048.081.128.148.193.214c.182.182.361.377.494.599c.201.335.299.718.299 1.108v2a1 1 0 0 1-1 1h-4a4 4 0 0 1-8 0");
}

.qqa18obri {
  d: path("M9 10h6a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2m5 8v-1a1 1 0 0 1 2 0v1a4 4 0 0 1-8 0v-1a1 1 0 0 1 2 0v1a2 2 0 1 0 4 0");
}

</style>
