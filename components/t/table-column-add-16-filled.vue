<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="dea-f5f3p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:table-column-add-16-filled" /></template>
<style>
.dea-f5f3p {
  fill: currentColor;
  d: path("M11.5 7a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9m-5.477 4a5.5 5.5 0 0 0 .578 3H6.5A1.5 1.5 0 0 1 5 12.5V11zM11.5 9a.5.5 0 0 0-.5.5V11H9.5a.5.5 0 0 0 0 1H11v1.5a.5.5 0 0 0 1 0V12h1.5a.5.5 0 0 0 0-1H12V9.5a.5.5 0 0 0-.5-.5M11 6.023A5.5 5.5 0 0 0 6.208 10H5V6h6zM9.5 2A1.5 1.5 0 0 1 11 3.5V5H5V3.5A1.5 1.5 0 0 1 6.5 2z");
}

</style>
