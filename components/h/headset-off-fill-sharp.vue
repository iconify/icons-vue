<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tor48tbpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:headset-off-fill-sharp" /></template>
<style>
.tor48tbpt {
  fill: currentColor;
  d: path("M3.707 22.707a.999.999 0 1 1-1.414-1.414L5.586 18H3a1 1 0 0 1-1-1v-7a1 1 0 0 1 1-1h1.061a8 8 0 0 1 14.333-3.809l2.899-2.898a.999.999 0 1 1 1.414 1.414ZM6.082 9H8a1 1 0 0 1 1 1v4.586l7.961-7.962A6 6 0 0 0 6.082 9M21 9a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1h-8a1 1 0 0 1 0-2h7v-2h-4a1 1 0 0 1-1-1v-2.757L20.243 9Z");
}

</style>
