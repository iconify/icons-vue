<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s3yxbhdpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:archive-restore-fill" /></template>
<style>
.s3yxbhdpc {
  fill: currentColor;
  d: path("M5 3h14a3 3 0 0 1 0 6H5a3 3 0 0 1 0-6m15 8v7a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3v-7Zm-7 7v-1.586l1.293 1.293a.999.999 0 1 0 1.414-1.414l-3-3a1 1 0 0 0-1.414 0l-3 3a.999.999 0 1 0 1.414 1.414L11 16.414V18a1 1 0 0 0 2 0");
}

</style>
