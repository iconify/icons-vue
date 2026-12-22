<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nb-pjxbsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:engine-fill-round" /></template>
<style>
.nb-pjxbsy {
  fill: currentColor;
  d: path("M13 3a1 1 0 0 1 0 2h-1v2h.382a2 2 0 0 1 1.789 1.106L15.618 11H17a2 2 0 0 1 2-2h.5a2.5 2.5 0 0 1 2.5 2.5v5a2.5 2.5 0 0 1-2.5 2.5H19a2 2 0 0 1-2-2h-2v2a2 2 0 0 1-2 2h-2.382a2 2 0 0 1-1.789-1.106L7.382 17H7a2 2 0 0 1-2-2v-1H4v1a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0v1h1v-.586A2 2 0 0 1 5.586 10L8 7.586A2 2 0 0 1 9.414 7H10V5H9a1 1 0 0 1 0-2Z");
}

</style>
