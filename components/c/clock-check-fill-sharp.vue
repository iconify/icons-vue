<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkmdtjbwl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clock-check-fill-sharp" /></template>
<style>
.lkmdtjbwl {
  fill: currentColor;
  d: path("m18.875 13.875l-1.293 1.293a1 1 0 0 1-1.175.177a3.004 3.004 0 0 0-4.317 3.406A1 1 0 0 1 11.137 20a9.002 9.002 0 1 1 4.512-16.707a9 9 0 0 1 4.163 9.543a1 1 0 0 1-.439.638q-.27.174-.498.401M12 7a1 1 0 0 0-2 0v4a1 1 0 0 0 1 1h3a1 1 0 0 0 0-2h-2Zm5 11.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

</style>
