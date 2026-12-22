<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z6vnxnb6m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-vector-fill-sharp" /></template>
<style>
.z6vnxnb6m {
  fill: currentColor;
  d: path("M5 2h8c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v1a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1m8 2v5h5Zm1 8a1 1 0 0 1 1 1v1h5a1 1 0 0 1 0 2h-1.362a5.7 5.7 0 0 1 1.076 2H20a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1h-2a1 1 0 0 1-1-1v-2a1 1 0 0 1 .609-.92c-.499-1.082-1.456-1.755-2.609-1.985V17a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1v-.905c-1.153.23-2.11.903-2.609 1.985A1 1 0 0 1 7 19v2a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1v-2a1 1 0 0 1 1-1h.286a5.7 5.7 0 0 1 1.076-2H4a1 1 0 0 1 0-2h5v-1a1 1 0 0 1 1-1Zm-1 2h-2v2h2Z");
}

</style>
