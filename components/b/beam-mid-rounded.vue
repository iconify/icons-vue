<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y4lvq0bkw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols:beam-mid-rounded" /></template>
<style>
.y4lvq0bkw {
  fill: currentColor;
  d: path("M21 12q0 1.325-.162 2.65t-.538 2.6q-.25.85-1.012 1.263t-1.638.237L4.6 16.15q-.7-.125-1.15-.687T3 14.175v-4.35q0-.725.45-1.287T4.6 7.85l13.05-2.6q.875-.175 1.625.25T20.3 6.75q.35 1.25.525 2.563T21 12");
}

</style>
