<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hm2bswbdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-dashed-user-fill-sharp" /></template>
<style>
.hm2bswbdf {
  fill: currentColor;
  d: path("M2 6V3a1 1 0 0 1 1-1h3a1 1 0 0 1 0 2H4v2a1 1 0 0 1-2 0m8-4h4a1 1 0 0 1 0 2h-4a1 1 0 0 1 0-2m8 0h3a1 1 0 0 1 1 1v3a1 1 0 0 1-2 0V4h-2a1 1 0 0 1 0-2M8.315 8.443a4.001 4.001 0 0 1 7.37 3.114a4.001 4.001 0 0 1-7.37-3.114M2 14v-4a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0m20-4v4a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0M3 22a1 1 0 0 1-1-1v-3a1 1 0 0 1 2 0v2h1.366a7.5 7.5 0 0 1 13.268 0H20v-2a1 1 0 0 1 2 0v3a1 1 0 0 1-1 1Z");
}

</style>
