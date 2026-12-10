<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="lc817h5rz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:panel-square-right-text-20-regular" /></template>
<style>
.lc817h5rz {
  fill: currentColor;
  d: path("M14 3a3 3 0 0 1 3 3v8a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3zm-2 13h2a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2h-2zM6 4a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h5V4zm8.5 9a.5.5 0 0 1 0 1h-1a.5.5 0 0 1 0-1zm0-3.5a.5.5 0 0 1 0 1h-1a.5.5 0 0 1 0-1zm0-3.5a.5.5 0 0 1 0 1h-1a.5.5 0 0 1 0-1z");
}

</style>
