<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nbsba1y3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-wav-fill-sharp" /></template>
<style>
.nbsba1y3z {
  fill: currentColor;
  d: path("M5 2h8c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1m8 2v5h5Zm6 13.838l1.051-3.154a1 1 0 1 1 1.898.632l-2 6a1 1 0 0 1-1.898 0l-2-6A.999.999 0 0 1 17.2 14.02c.35.072.636.325.749.664Zm-14.617-.625a1 1 0 0 1 1.234 0l.397-2.377a.999.999 0 1 1 1.972.328l-1 6a.999.999 0 0 1-1.935.152L5 21.162l-.051.154a1 1 0 0 1-1.935-.152l-1-6a.999.999 0 1 1 1.972-.328ZM9 17a3 3 0 1 1 6 0v4a1 1 0 0 1-2 0v-1h-2v1a1 1 0 0 1-2 0Zm4 1v-1a1 1 0 0 0-2 0v1Z");
}

</style>
