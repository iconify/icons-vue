<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i1rg5m3ga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-hash-fill-round" /></template>
<style>
.i1rg5m3ga {
  fill: currentColor;
  d: path("M2 7a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v10a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H7a5 5 0 0 1-5-5Zm9.62 2l.361-1.804a1.001 1.001 0 0 0-1.962-.392L9.58 9H8a1 1 0 0 0 0 2h1.18l-.4 2H8a1 1 0 0 0 0 2h.38l-.361 1.804a1.001 1.001 0 0 0 1.962.392L10.42 15h1.96l-.361 1.804a1.001 1.001 0 0 0 1.962.392L14.42 15H16a1 1 0 0 0 0-2h-1.18l.4-2H16a1 1 0 0 0 0-2h-.38l.361-1.804a1.001 1.001 0 0 0-1.962-.392L13.58 9Zm1.56 2l-.4 2h-1.96l.4-2Z");
}

</style>
