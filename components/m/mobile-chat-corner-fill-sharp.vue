<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kpmkie2jg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-chat-corner-fill-sharp" /></template>
<style>
.kpmkie2jg {
  fill: currentColor;
  d: path("M12 15v6a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v8.529a1 1 0 0 1-.501.866A3 3 0 0 0 12 15m3.707 6.707A1 1 0 0 1 14 21v-6a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1h-3.586Z");
}

</style>
