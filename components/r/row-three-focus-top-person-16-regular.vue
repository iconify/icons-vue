<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="sdqa8jbnn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:row-three-focus-top-person-16-regular" /></template>
<style>
.sdqa8jbnn {
  fill: currentColor;
  d: path("M7.5 11a2.5 2.5 0 0 0-.45 1H5a1 1 0 1 0 0 2h2.367c.19.36.457.697.805.987l.016.013H5a2 2 0 1 1 0-4zm6 0a1.5 1.5 0 0 1 1.5 1.5c0 1.245-1 2.5-3.5 2.5S8 13.75 8 12.5A1.5 1.5 0 0 1 9.5 11zM9.269 6a3 3 0 0 0-.595 1H5a1 1 0 0 0 0 2h3.674c.132.373.333.712.592 1H5a2 2 0 1 1 0-4zM11.5 6a2 2 0 1 1 0 4a2 2 0 0 1 0-4M11 1a2 2 0 1 1 0 4H5a2 2 0 1 1 0-4z");
}

</style>
