<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uvvoo314q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-pause-fill" /></template>
<style>
.uvvoo314q {
  fill: currentColor;
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Zm9 4a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0Zm4 0a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0Z");
}

</style>
