<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p_rzchbol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:layout-board-fill" /></template>
<style>
.p_rzchbol {
  fill: currentColor;
  d: path("M11 8H3V6a3 3 0 0 1 3-3h5Zm10-2v8h-8V3h5a3 3 0 0 1 3 3m-10 4v11H6a3 3 0 0 1-3-3v-8Zm2 11v-5h8v2a3 3 0 0 1-3 3Z");
}

</style>
