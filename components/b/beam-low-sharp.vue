<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e7c17vjcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols:beam-low-sharp" /></template>
<style>
.e7c17vjcy {
  fill: currentColor;
  d: path("M3 16.075v-8.15L20.8 9.05q.125.9.163 1.663T21 12t-.038 1.288t-.162 1.662z");
}

</style>
