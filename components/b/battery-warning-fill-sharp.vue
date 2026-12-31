<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fir8cqxws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:battery-warning-fill-sharp" /></template>
<style>
.fir8cqxws {
  fill: currentColor;
  d: path("M2 7a1 1 0 0 1 1-1h15a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Zm8 1v5a1 1 0 0 0 2 0V8a1 1 0 0 0-2 0m12 6a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0Zm-11 3h.01a1 1 0 0 0 0-2H11a1 1 0 0 0 0 2");
}

</style>
