<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="rwi3m2b2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-plain-16-filled" /></template>
<style>
.rwi3m2b2r {
  fill: currentColor;
  d: path("M4 7H3v1.5h3V7H5V4H4zm10 0h1v6h-1.5v-.5h-1v.5H11v-1H9.5V9.5H11v-1h2.5V7H11v1H9.5V6.5H11v-1h3zm-3 4.5h1.5V11h1v-1H11zM6.5 7h1v3h1v3H7v-3H2v3H.5v-3h1V7h1V4h1.25V2.5h1.5V4H6.5z");
}

</style>
