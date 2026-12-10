<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="es-9b6zzi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:image-desktop-20-regular" /></template>
<style>
.es-9b6zzi {
  fill: currentColor;
  d: path("M19 12a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1h-2v1h.5a.5.5 0 0 1 0 1h-4a.5.5 0 0 1 0-1h.5v-1h-2a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1zm-5-9a3 3 0 0 1 3 3v5h-1V6a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v8c0 .373.102.722.28 1.02l4.668-4.588a1.5 1.5 0 0 1 2.104 0l.61.598a2 2 0 0 0-.966.454l-.345-.338a.5.5 0 0 0-.702 0l-4.66 4.58A2 2 0 0 0 6 16h4v1H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3zm-1.5 3a1.5 1.5 0 1 1 0 3a1.5 1.5 0 0 1 0-3m0 1a.5.5 0 1 0 0 1a.5.5 0 0 0 0-1");
}

</style>
