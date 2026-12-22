<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n6_a_kbaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-edit-fill-round" /></template>
<style>
.n6_a_kbaf {
  fill: currentColor;
  d: path("M6.26 8.045C6.794 6.596 7.715 5.283 9 4.408a6.17 6.17 0 0 1 4.398-1.022a6 6 0 0 1 2.151.755c2.147 1.246 3.217 3.547 3.415 5.951A5.002 5.002 0 0 1 18 20H7a6 6 0 0 1-.74-11.955M8 14v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293L15 13.414a2 2 0 0 0 0-2.828L14.414 10a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 14");
}

</style>
