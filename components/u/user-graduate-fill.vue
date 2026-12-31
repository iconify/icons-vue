<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ax4-eoq4p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-graduate-fill" /></template>
<style>
.ax4-eoq4p {
  fill: currentColor;
  d: path("M21 6.014V11a1 1 0 0 1-2 0V7.443l-2 .75V9A5 5 0 0 1 7 9v-.807L3.649 6.936a1 1 0 0 1 0-1.872l7.649-2.869a2 2 0 0 1 1.404 0l7.649 2.869A1 1 0 0 1 21 6ZM9 9a3 3 0 1 0 6 0v-.057l-2.298.862a2 2 0 0 1-1.404 0L9 8.943Zm11 13H4a1 1 0 0 1-1-1c0-.829.336-1.577.865-2.203c.552-.651 1.272-1.14 2.031-1.52C7.741 16.355 9.953 16 12 16s4.259.355 6.104 1.277c.759.38 1.479.869 2.031 1.52c.529.626.865 1.374.865 2.203a1 1 0 0 1-1 1");
}

</style>
