<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nl-k0cb6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-skip-back-fill" /></template>
<style>
.nl-k0cb6c {
  fill: currentColor;
  d: path("M2.786 8.107C4.936 3.02 10.804.639 15.892 2.788s7.469 8.016 5.32 13.104s-8.016 7.469-13.104 5.32S.637 13.195 2.786 8.107m10.8.479l-2 2a2 2 0 0 0 0 2.828l2 2A2 2 0 0 0 17 14v-4a2 2 0 0 0-3.414-1.414M9 15V9a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0");
}

</style>
