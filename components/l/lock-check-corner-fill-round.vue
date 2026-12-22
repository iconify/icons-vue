<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s3ekxkbrb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-check-corner-fill-round" /></template>
<style>
.s3ekxkbrb {
  fill: currentColor;
  d: path("M7 8.099V7a5 5 0 0 1 10 0v1.1a5 5 0 0 1 3.241 2.25c.305.486.523 1.022.645 1.583a1 1 0 0 1-.705 1.176a2.96 2.96 0 0 0-1.307.767l-1.292 1.292a1 1 0 0 1-1.175.177a3.006 3.006 0 0 0-3.532 4.78l.168.168A1 1 0 0 1 12.336 22H8a5 5 0 0 1-5-5v-4a5.01 5.01 0 0 1 4-4.901M15 8V7a3 3 0 1 0-6 0v1Zm.707 9.293L17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414");
}

</style>
