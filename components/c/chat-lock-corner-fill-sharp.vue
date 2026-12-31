<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l3sdufbcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-lock-corner-fill-sharp" /></template>
<style>
.l3sdufbcy {
  fill: currentColor;
  d: path("M11 18H7.414l-3.707 3.707A1 1 0 0 1 2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v7.797a1.002 1.002 0 0 1-1.5.866a4.9 4.9 0 0 0-2.08-.651a4.94 4.94 0 0 0-2.162.295a5 5 0 0 0-1.83 1.189a4.9 4.9 0 0 0-1.152 1.848c-.056.16-.152.302-.278.415A3 3 0 0 0 12 17a1 1 0 0 1-1 1m11-1v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1a3 3 0 1 1 6 0a1 1 0 0 1 1 1m-3-1a1 1 0 0 0-2 0Zm-3 2v2h4v-2Z");
}

</style>
