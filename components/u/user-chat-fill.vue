<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y2u_d8clb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-chat-fill" /></template>
<style>
.y2u_d8clb {
  fill: currentColor;
  d: path("m16.414 10l-1.707 1.707A1 1 0 0 1 13 11V4a2 2 0 0 1 2-2h5a2 2 0 0 1 2 2v4a2 2 0 0 1-2 2ZM4.315 9.443a4.001 4.001 0 0 1 7.37 3.114a4.001 4.001 0 0 1-7.37-3.114M13 22H3a1 1 0 0 1-1-1c0-.706.174-1.402.509-2.024a5.1 5.1 0 0 1 1.331-1.585C5.009 16.456 6.513 16 8 16s2.991.456 4.16 1.391a5.1 5.1 0 0 1 1.331 1.585c.335.622.509 1.318.509 2.024a1 1 0 0 1-1 1");
}

</style>
