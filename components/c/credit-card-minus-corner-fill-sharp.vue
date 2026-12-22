<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_tzjpb1f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-minus-corner-fill-sharp" /></template>
<style>
.m_tzjpb1f {
  fill: currentColor;
  d: path("M22 5v3H2V5a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1M2 10h20v3a1 1 0 0 1-1 1h-6a2.996 2.996 0 0 0-3.005 2.999a2.96 2.96 0 0 0 .401 1.502A1 1 0 0 1 11.529 20H3a1 1 0 0 1-1-1Zm5 4a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Zm8 2h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
