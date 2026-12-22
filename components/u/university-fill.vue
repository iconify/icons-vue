<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ureqn6b8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:university-fill" /></template>
<style>
.ureqn6b8k {
  fill: currentColor;
  d: path("M12.702 9.805a2 2 0 0 1-1.404 0L3.649 6.936a1 1 0 0 1 0-1.872l7.649-2.869a2 2 0 0 1 1.404 0l7.649 2.869A1 1 0 0 1 21 6v3a1 1 0 0 1-2 0V7.443ZM7 12v5a1 1 0 0 1-2 0v-5a1 1 0 0 1 2 0m4 0v5a1 1 0 0 1-2 0v-5a1 1 0 0 1 2 0m4 0v5a1 1 0 0 1-2 0v-5a1 1 0 0 1 2 0m4 0v5a1 1 0 0 1-2 0v-5a1 1 0 0 1 2 0m2 8a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Z");
}

</style>
