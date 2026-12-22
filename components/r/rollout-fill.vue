<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ts75hobqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rollout-fill" /></template>
<style>
.ts75hobqm {
  fill: currentColor;
  d: path("m18.707 4.293l3 3a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414-1.414L18.586 9H15v4a2 2 0 0 1-2 2H9v4a2 2 0 0 1-2 2H3a1 1 0 0 1 0-2h4v-4a2 2 0 0 1 2-2h4V9a2 2 0 0 1 2-2h3.586l-1.293-1.293a1 1 0 0 1 1.414-1.414");
}

</style>
