<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yweqdbbkj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-edit-fill" /></template>
<style>
.yweqdbbkj {
  fill: currentColor;
  d: path("M12.414 5H19a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293ZM8 14v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293L15 13.414a2 2 0 0 0 0-2.828L14.414 10a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 14");
}

</style>
