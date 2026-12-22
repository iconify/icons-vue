<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ddsxeacnc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-plus-corner-fill-sharp" /></template>
<style>
.ddsxeacnc {
  fill: currentColor;
  d: path("M4 3h16a1 1 0 0 1 1 1v7.53a1 1 0 0 1-1.5.866A2.95 2.95 0 0 0 18.169 12a2.96 2.96 0 0 0-1.368.245a3 3 0 0 0-1.111.834c-.302.36-.513.786-.618 1.244a1 1 0 0 1-.749.749a2.96 2.96 0 0 0-1.244.618a3 3 0 0 0-.683 3.81a.998.998 0 0 1-.866 1.5H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1m15 12v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
