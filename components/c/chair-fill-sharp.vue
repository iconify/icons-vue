<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w9wy14hjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chair-fill-sharp" /></template>
<style>
.w9wy14hjl {
  fill: currentColor;
  d: path("m6.1 11.95l.905-9.05A1 1 0 0 1 8 2h8a1 1 0 0 1 .995.9l.905 9.05ZM20 14v3a1 1 0 0 1-1 1h-1v3a1 1 0 0 1-2 0v-3H8v3a1 1 0 0 1-2 0v-3H5a1 1 0 0 1-1-1v-3Z");
}

</style>
