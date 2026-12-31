<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wkvyaqzwe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:minus-large-fill-round" /></template>
<style>
.wkvyaqzwe {
  fill: currentColor;
  d: path("M3 11h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2");
}

</style>
