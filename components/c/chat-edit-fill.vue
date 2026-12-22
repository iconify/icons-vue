<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ddga4u2du"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-edit-fill" /></template>
<style>
.ddga4u2du {
  fill: currentColor;
  d: path("M8 18c-.468 0-.98.395-1.293.707l-2 2a1.36 1.36 0 0 1-1.186.382C2.572 20.928 2 19.898 2 19V5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3Zm0-7v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293L15 10.414a2 2 0 0 0 0-2.828L14.414 7a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 11");
}

</style>
