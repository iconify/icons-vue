<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yuttlgbsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cards-fill" /></template>
<style>
.yuttlgbsl {
  fill: currentColor;
  d: path("m12.724 2.058l6.864 1.373a3 3 0 0 1 2.354 3.53l-1.765 8.825a3 3 0 0 1-1.794 2.184a1 1 0 0 1-.766-1.848c.309-.128.533-.401.599-.728l1.765-8.825a1 1 0 0 0-.785-1.177l-6.864-1.373a1 1 0 0 0-1.062.481a1 1 0 0 1-1.732-1a3 3 0 0 1 3.186-1.442M2 10a3 3 0 0 1 3-3h7a3 3 0 0 1 3 3v9a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Z");
}

</style>
