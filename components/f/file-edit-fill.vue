<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l3kd6cnhw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-edit-fill" /></template>
<style>
.l3kd6cnhw {
  fill: currentColor;
  d: path("M19.707 8.293A1 1 0 0 1 20 9v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293ZM13 7a2 2 0 0 0 2 2h3l-5-5ZM8 18a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293L15 15.414a2 2 0 0 0 0-2.828L14.414 12a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 16Z");
}

</style>
