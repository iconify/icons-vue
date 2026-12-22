<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8m_eabfh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-down-fill-round" /></template>
<style>
.n8m_eabfh {
  fill: currentColor;
  d: path("M15 9a1.416 1.416 0 0 1 1 2.414L13.414 14a2 2 0 0 1-2.828 0L8 11.414A1.416 1.416 0 0 1 9 9Z");
}

</style>
