<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jpsme6q3w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:row-three-focus-bottom-person-24-light" /></template>
<style>
.jpsme6q3w {
  fill: currentColor;
  d: path("M20.228 18c.978 0 1.772.794 1.772 1.773v.102C22 21.431 20.714 23 17.5 23S13 21.437 13 19.875v-.102c0-.98.793-1.773 1.773-1.773zm-5.89-2c.178.375.42.713.714 1h-.28A2.773 2.773 0 0 0 12 19.773v.102c0 .74.214 1.48.665 2.125H7a3 3 0 1 1 0-6zm3.162-4a2.5 2.5 0 1 1 0 5a2.5 2.5 0 0 1 0-5M17 9a3 3 0 0 1 3 3l-.002.05a3.5 3.5 0 0 0-1.136-.775A2 2 0 0 0 17 10H7a2 2 0 1 0 0 4h7.036a3.5 3.5 0 0 0 0 1H7a3 3 0 1 1 0-6zm0-7a3 3 0 1 1 0 6H7a3 3 0 0 1 0-6zM7 3a2 2 0 1 0 0 4h10a2 2 0 1 0 0-4z");
}

</style>
