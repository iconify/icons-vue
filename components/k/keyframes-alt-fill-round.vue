<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cyd-2tbtl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyframes-alt-fill-round" /></template>
<style>
.cyd-2tbtl {
  fill: currentColor;
  d: path("M15.707 10.293a2.414 2.414 0 0 1 0 3.414l-3 3a.999.999 0 1 1-1.414-1.414l3-3a.414.414 0 0 0 0-.586l-3-3a.999.999 0 1 1 1.414-1.414Zm6 0a2.414 2.414 0 0 1 0 3.414l-3 3a.999.999 0 1 1-1.414-1.414l3-3a.414.414 0 0 0 0-.586l-3-3a1 1 0 0 1 1.414-1.414Zm-13-1l1 1a2.414 2.414 0 0 1 0 3.414l-2 2a2.414 2.414 0 0 1-3.414 0l-2-2a2.414 2.414 0 0 1 0-3.414l2-2a2.414 2.414 0 0 1 3.414 0Z");
}

</style>
