<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nmd9notse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inboxes-fill-sharp" /></template>
<style>
.nmd9notse {
  fill: currentColor;
  d: path("m2.051 8.684l2-6A1 1 0 0 1 5 2h14a1 1 0 0 1 .949.684l1.999 5.999l.001.001A1 1 0 0 1 22 9v5h-6a1 1 0 0 0-.707.293L13.586 16h-3.172l-1.707-1.707A1 1 0 0 0 8 14H2V9a1 1 0 0 1 .051-.316M18.279 4H5.721L4.387 8H8c.265 0 .52.105.707.293L10.414 10h3.172l1.707-1.707A1 1 0 0 1 16 8h3.613ZM7.586 16l1.707 1.707A1 1 0 0 0 10 18h4c.265 0 .52-.105.707-.293L16.414 16H22v5a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-5Z");
}

</style>
