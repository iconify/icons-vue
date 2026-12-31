<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ah5nkbcmw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:key-close-corner-fill-round" /></template>
<style>
.ah5nkbcmw {
  fill: currentColor;
  d: path("m9.172 9.164l6.871-6.871a.999.999 0 1 1 1.414 1.414l-.543.543l1.793 1.793a1 1 0 0 1-1.363 1.462a.999.999 0 0 1-1.462 1.363l-1.793-1.793l-3.503 3.503a4.536 4.536 0 1 1-1.414-1.414m7.535 6.129L18 16.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 18l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 19.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 18l-1.293-1.293a.999.999 0 1 1 1.414-1.414");
}

</style>
