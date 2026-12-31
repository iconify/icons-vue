<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f9mhzn5dd"/><path class="h98593p0p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-lock-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f9mhzn5dd {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11 18H7.414l-3.707 3.707A1 1 0 0 1 2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v7.797a1.002 1.002 0 0 1-1.5.866a4.9 4.9 0 0 0-2.08-.651a4.94 4.94 0 0 0-2.162.295a5 5 0 0 0-1.83 1.189a4.9 4.9 0 0 0-1.152 1.848c-.056.16-.152.302-.278.415A3 3 0 0 0 12 17a1 1 0 0 1-1 1");
}

.h98593p0p {
  d: path("M15 16a3 3 0 1 1 6 0a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1m2 0h2a1 1 0 0 0-2 0");
}

</style>
