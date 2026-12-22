<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xlb8e8qzt"/><path class="baoppdb9q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:zap-bulk-sharp" /></template>
<style>
.baoppdb9q {
  d: path("M14.75 3v6H19a1 1 0 0 1 .783 1.623l-8.75 11A1.002 1.002 0 0 1 9.25 21v-6H5a1 1 0 0 1-.783-1.623l8.75-11A1.002 1.002 0 0 1 14.75 3m-2 2.864L7.073 13h3.177a1 1 0 0 1 1 1v4.136L16.927 11H13.75a1 1 0 0 1-1-1Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.xlb8e8qzt {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12.967 2.377A1.002 1.002 0 0 1 14.75 3v6H19a1 1 0 0 1 .783 1.623l-8.75 11A1.002 1.002 0 0 1 9.25 21v-6H5a1 1 0 0 1-.783-1.623Z");
}

</style>
