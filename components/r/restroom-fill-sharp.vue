<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d1nfmzd4g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:restroom-fill-sharp" /></template>
<style>
.d1nfmzd4g {
  fill: currentColor;
  d: path("M4.236 3.832A3 3 0 1 1 9.763 6.17a3 3 0 0 1-5.527-2.338m10 0a3 3 0 1 1 5.527 2.338a3 3 0 0 1-5.527-2.338M12 10v3a1 1 0 0 1-1 1h-1v7a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1v-7H3a1 1 0 0 1-1-1v-3a1 1 0 0 1 1-1h8a1 1 0 0 1 1 1m6.936-.351l3 8A1 1 0 0 1 21 19h-1v2a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1v-2h-1a1 1 0 0 1-.936-1.351l3-8A1 1 0 0 1 16 9h2a1 1 0 0 1 .936.649");
}

</style>
