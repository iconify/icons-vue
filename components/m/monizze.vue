<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="vjjnzmbmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:monizze" /></template>
<style>
.vjjnzmbmz {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M16.154 14.17c1.335.342 2.583.95 3.857 1.475s2.611.976 3.99.976s2.714-.451 3.988-.976c1.274-.526 2.523-1.133 3.857-1.474c2.983-.761 6.302-.07 8.733 1.819c2.43 1.888 3.921 4.933 3.921 8.01s-1.49 6.123-3.921 8.01s-5.75 2.58-8.733 1.82c-1.335-.342-2.583-.95-3.857-1.475c-1.273-.525-2.61-.976-3.989-.976s-2.715.451-3.989.976c-1.274.526-2.522 1.133-3.857 1.474c-2.982.761-6.301.07-8.732-1.819S3.5 27.077 3.5 24s1.49-6.123 3.922-8.01s5.75-2.58 8.732-1.82");
}

</style>
