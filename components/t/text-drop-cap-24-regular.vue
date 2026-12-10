<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pt5wx1b_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-drop-cap-24-regular" /></template>
<style>
.pt5wx1b_c {
  fill: currentColor;
  d: path("M20.25 18a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1 0-1.5zM8 3.5c.31 0 .587.19.7.48l4.25 11a.75.75 0 1 1-1.4.54L10.19 12H5.81l-1.36 3.52a.75.75 0 0 1-1.4-.54l4.25-11l.05-.104A.75.75 0 0 1 8 3.5m12.25 10a.75.75 0 0 1 0 1.5h-4.5a.75.75 0 0 1 0-1.5zm-13.861-3H9.61L8 6.33zM20.25 9a.75.75 0 0 1 0 1.5h-4.5a.75.75 0 0 1 0-1.5zm0-4.5a.75.75 0 0 1 0 1.5h-4.5a.75.75 0 0 1 0-1.5z");
}

</style>
