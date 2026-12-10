<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="ryp-5myum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:table-offset-16-filled" /></template>
<style>
.ryp-5myum {
  fill: currentColor;
  d: path("M10 14H4.5A2.5 2.5 0 0 1 2 11.5V11h8zm4-2.5a2.5 2.5 0 0 1-2.5 2.5H11v-3h3zM5 10H2V6h3zm9 0H6V6h8zm-4-5H2v-.5A2.5 2.5 0 0 1 4.5 2H10zm1.5-3A2.5 2.5 0 0 1 14 4.5V5h-3V2z");
}

</style>
