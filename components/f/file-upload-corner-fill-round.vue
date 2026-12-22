<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jbb7-t8xb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-upload-corner-fill-round" /></template>
<style>
.jbb7-t8xb {
  fill: currentColor;
  d: path("M18.018 12h-.03a3 3 0 0 0-2.113.875l-3 3a3.006 3.006 0 0 0 0 4.25l.168.168A1 1 0 0 1 12.336 22H9a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5h4c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2.121a1 1 0 0 1-1.248.969a3 3 0 0 0-.734-.09M13 4v2a2 2 0 0 0 2 2h2Zm7.293 14.707L19 17.414V21a1 1 0 0 1-2 0v-3.586l-1.293 1.293a.999.999 0 1 1-1.414-1.414l3-3a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414");
}

</style>
