<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="b_53mja7h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:document-one-page-arrow-down-16-filled" /></template>
<style>
.b_53mja7h {
  fill: currentColor;
  d: path("M10.5 7a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9m.5-6a2 2 0 0 1 2 2v3.6A5.5 5.5 0 0 0 6.258 15H5a2 2 0 0 1-2-2V3a2 2 0 0 1 2-2zm-.5 8a.5.5 0 0 0-.5.5v2.793l-1.146-1.146a.5.5 0 1 0-.708.707l2.002 2.002a.5.5 0 0 0 .35.144h.005a.5.5 0 0 0 .35-.146l2-2a.5.5 0 1 0-.707-.707L11 12.293V9.5a.5.5 0 0 0-.5-.5M6.41 4.008A.5.5 0 0 0 6.5 5h3l.09-.008A.5.5 0 0 0 9.5 4h-3z");
}

</style>
