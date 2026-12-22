<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ld-v50t-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-lock-corner-fill-sharp" /></template>
<style>
.ld-v50t-k {
  fill: currentColor;
  d: path("M12 17v3a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h7c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1v4.797a1 1 0 0 1-1.5.866a5.012 5.012 0 0 0-7.224 2.681c-.056.16-.152.302-.278.415A3 3 0 0 0 12 17m10 0v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1a3 3 0 1 1 6 0a1 1 0 0 1 1 1m-3-1a1 1 0 0 0-2 0Zm-3 2v2h4v-2Z");
}

</style>
