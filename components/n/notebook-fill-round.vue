<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jc-m_ibos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:notebook-fill-round" /></template>
<style>
.jc-m_ibos {
  fill: currentColor;
  d: path("M9 21V3h7a5 5 0 0 1 5 5v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 21ZM7 3.099v17.802A5.01 5.01 0 0 1 3 16V8a5.01 5.01 0 0 1 4-4.901M12 7a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2Zm4 4h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
