<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rpmjkqb9b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-music-note-fill" /></template>
<style>
.rpmjkqb9b {
  fill: currentColor;
  d: path("M12.414 5H19a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293ZM13 15v-3.613l1.684.562a1.001 1.001 0 0 0 .632-1.898l-3-1A1.002 1.002 0 0 0 11 10v3a2 2 0 1 0 2 2");
}

</style>
