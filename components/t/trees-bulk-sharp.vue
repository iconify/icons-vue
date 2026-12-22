<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o5aijszdr"/><path class="hlwo88zgw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:trees-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.hlwo88zgw {
  d: path("m13.168 5.445l2-3a1 1 0 0 1 1.646-.026l5 7A1 1 0 0 1 21 11h-1.483l2.402 5.606A.997.997 0 0 1 21 18h-3v3a1 1 0 0 1-2 0v-4a1 1 0 0 1 1-1h2.483l-2.402-5.606A.997.997 0 0 1 18 9h1.057l-3.029-4.24l-1.196 1.795a1 1 0 0 1-1.664-1.11M7 21v-4a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0");
}

.o5aijszdr {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m8.832 4.445l4 6A1 1 0 0 1 12 12h-.382l2.276 4.553A1 1 0 0 1 13 18H3a1 1 0 0 1-.894-1.447L4.382 12H4a1 1 0 0 1-.832-1.555l4-6a1 1 0 0 1 1.664 0");
}

</style>
