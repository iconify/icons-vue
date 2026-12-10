<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="hm4z5u53e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:door-search-16-filled" /></template>
<style>
.hm4z5u53e {
  fill: currentColor;
  d: path("M6.759 1a4.5 4.5 0 0 0 5.682 6.562l.559.56V13a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V3a2 2 0 0 1 2-2zM6 7a1 1 0 1 0 0 2a1 1 0 0 0 0-2m4.5-7a3.5 3.5 0 0 1 2.804 5.596l2.55 2.55a.5.5 0 1 1-.707.708l-2.551-2.551A3.5 3.5 0 1 1 10.5 0m0 1a2.5 2.5 0 1 0 0 5a2.5 2.5 0 0 0 0-5");
}

</style>
