<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r1kr1ru5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:megaphone-fill" /></template>
<style>
.r1kr1ru5v {
  fill: currentColor;
  d: path("M12 15.618V6.382l6.553-3.276c.356-.181.75-.274 1.149-.273C20.924 2.836 22 3.735 22 5v12c0 1.265-1.076 2.164-2.298 2.167a2.5 2.5 0 0 1-1.149-.273ZM10 7v6H5a3 3 0 0 1 0-6Zm0 8v4a3 3 0 1 1-6 0v-4Z");
}

</style>
