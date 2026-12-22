<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pgndefb6z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-warning-corner-fill-sharp" /></template>
<style>
.pgndefb6z {
  fill: currentColor;
  d: path("M15 14.988v2.441c0 .237-.084.466-.237.647a20.4 20.4 0 0 1-4.206 3.755a1 1 0 0 1-1.112.001c-1.854-1.237-3.557-2.817-4.876-4.616a14 14 0 0 1-1.832-3.314A10.9 10.9 0 0 1 2 10a8 8 0 0 1 16 0q0 .632-.076 1.26a1 1 0 0 1-.726.843A3 3 0 0 0 15 14.988M7.236 7.832a3 3 0 1 0 5.527 2.335a3 3 0 0 0-5.527-2.335M19 15v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0m-1 5h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2");
}

</style>
