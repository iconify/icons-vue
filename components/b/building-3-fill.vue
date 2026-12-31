<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ytvhjqbbe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-3-fill" /></template>
<style>
.ytvhjqbbe {
  fill: currentColor;
  d: path("M6 10.919V6a3 3 0 0 1 3-3h8a3 3 0 0 1 3 3v13h1a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2h1v-5.039c0-.911.414-1.773 1.126-2.342ZM18 6a1 1 0 0 0-1-1H9a1 1 0 0 0-1 1v3.319l.126-.1a3 3 0 0 1 3.748 0l3 2.4A3 3 0 0 1 16 13.961V19h2Z");
}

</style>
