<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ubvyg3tfl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-play-fill" /></template>
<style>
.ubvyg3tfl {
  fill: currentColor;
  d: path("M12.414 5H19a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293Zm3.078 6.264l-3.5-2A2 2 0 0 0 9 11v4a2.002 2.002 0 0 0 2.992 1.736l3.5-2a2 2 0 0 0 0-3.472");
}

</style>
