<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a8980-b2t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-user-fill-sharp" /></template>
<style>
.a8980-b2t {
  fill: currentColor;
  d: path("M13 2c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v12a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1Zm0 7h5l-5-5Zm-3.764 2.832a3 3 0 1 0 5.527 2.335a3 3 0 0 0-5.527-2.335M9 20h6a1 1 0 0 0 1-1c0-.257-.075-.506-.209-.725C15.124 17.188 13.099 17 12 17s-3.124.188-3.791 1.275A1.4 1.4 0 0 0 8 19a1 1 0 0 0 1 1");
}

</style>
