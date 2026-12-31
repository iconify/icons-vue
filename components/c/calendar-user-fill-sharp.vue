<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awikx-bhx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-user-fill-sharp" /></template>
<style>
.awikx-bhx {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0ZM3 21V10h18v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1m6.5-7.5a2.5 2.5 0 1 0 5 0a2.5 2.5 0 0 0-5 0M15 20a1 1 0 0 0 1-1c0-.257-.075-.506-.209-.725C15.124 17.188 13.099 17 12 17s-3.124.188-3.791 1.275A1.4 1.4 0 0 0 8 19a1 1 0 0 0 1 1Z");
}

</style>
