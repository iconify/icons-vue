<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="mb936vbpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:panel-square-right-text-20-filled" /></template>
<style>
.mb936vbpt {
  fill: currentColor;
  d: path("M14 3a3 3 0 0 1 3 3v8a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3zM6 4a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h5V4zm7.5 9a.5.5 0 0 0 0 1h1a.5.5 0 0 0 0-1zm0-3.5a.5.5 0 0 0 0 1h1a.5.5 0 0 0 0-1zm0-3.5a.5.5 0 0 0 0 1h1a.5.5 0 0 0 0-1z");
}

</style>
