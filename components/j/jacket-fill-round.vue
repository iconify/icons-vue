<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d3ccgd-fl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:jacket-fill-round" /></template>
<style>
.d3ccgd-fl {
  fill: currentColor;
  d: path("M8.535 2h6.93L12 7.197Zm-1.922.723L11 9.303V22H9a3 3 0 0 1-3-3v-2.219l-2.317-.58a2 2 0 0 1-1.477-2.332l1.651-8.253a3 3 0 0 1 1.278-1.908ZM13 9.303l4.387-6.58l1.478.985a3 3 0 0 1 1.278 1.908l1.651 8.253a2 2 0 0 1-1.477 2.332l-2.317.58V19a3 3 0 0 1-3 3h-2Z");
}

</style>
