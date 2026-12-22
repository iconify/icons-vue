<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wsld8sbty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-edit-fill-round" /></template>
<style>
.wsld8sbty {
  fill: currentColor;
  d: path("M12.414 5H17a5 5 0 0 1 5 5v6a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 21H7a5 5 0 0 1-5-5V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293ZM8 14v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293L15 13.414a2 2 0 0 0 0-2.828L14.414 10a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 14");
}

</style>
