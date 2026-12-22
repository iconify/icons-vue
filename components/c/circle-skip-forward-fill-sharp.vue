<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0r73wb4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-skip-forward-fill-sharp" /></template>
<style>
.v0r73wb4x {
  fill: currentColor;
  d: path("M2.786 8.107C4.936 3.02 10.804.639 15.892 2.788s7.469 8.016 5.32 13.104s-8.016 7.469-13.104 5.32S.637 13.195 2.786 8.107M8.6 8.2A.999.999 0 0 0 7 9v6a.998.998 0 0 0 1.6.8l4-3a1 1 0 0 0 0-1.6ZM17 15V9a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0");
}

</style>
