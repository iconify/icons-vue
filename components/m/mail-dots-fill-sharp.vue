<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bio-yebgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-dots-fill-sharp" /></template>
<style>
.bio-yebgu {
  fill: currentColor;
  d: path("m20.586 4l-6 6H9.414l-6-6ZM8.293 11.707A1 1 0 0 0 9 12h6c.265 0 .52-.105.707-.293L22 5.414V19a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V5.414ZM8.01 15H8a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2M12 15a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2Zm4.01 0H16a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2");
}

</style>
