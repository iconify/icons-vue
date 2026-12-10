<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="akqn-bwfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:image-desktop-16-filled" /></template>
<style>
.akqn-bwfm {
  fill: currentColor;
  d: path("M15 8a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1h-2v1h.5a.5.5 0 0 1 0 1h-4a.5.5 0 0 1 0-1h.5v-1H8a1 1 0 0 1-1-1V9a1 1 0 0 1 1-1zm-8.972.678A2 2 0 0 0 6 9v4H3.5c-.51 0-.984-.152-1.379-.414zM10.5 1A2.5 2.5 0 0 1 13 3.5V7H8a2 2 0 0 0-.513.068a1.7 1.7 0 0 0-1.69.427L1.415 11.88A2.5 2.5 0 0 1 1 10.5v-7A2.5 2.5 0 0 1 3.5 1zM9.498 3.5a1.002 1.002 0 1 0 0 2.004a1.002 1.002 0 0 0 0-2.004");
}

</style>
