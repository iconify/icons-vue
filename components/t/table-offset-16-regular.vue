<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="jzsr-u31l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:table-offset-16-regular" /></template>
<style>
.jzsr-u31l {
  fill: currentColor;
  d: path("M11.5 2A2.5 2.5 0 0 1 14 4.5v7a2.5 2.5 0 0 1-2.5 2.5h-7A2.5 2.5 0 0 1 2 11.5v-7A2.5 2.5 0 0 1 4.5 2zM11 13h.5a1.5 1.5 0 0 0 1.5-1.5V11h-2zm-8-1.5A1.5 1.5 0 0 0 4.5 13H10v-2H3zM6 10h7V6H6zm-3 0h2V6H3zm8-5h2v-.5A1.5 1.5 0 0 0 11.5 3H11zM4.5 3A1.5 1.5 0 0 0 3 4.5V5h7V3z");
}

</style>
