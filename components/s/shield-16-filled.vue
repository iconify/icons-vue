<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="eyk5l2ack"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:shield-16-filled" /></template>
<style>
.eyk5l2ack {
  fill: currentColor;
  d: path("M8.005 15c-.05 0-.1 0-.15-.02C7.615 14.9 2 13.06 2 8V3.65c0-.25.19-.46.43-.5c.03 0 2.923-.41 5.285-2.06c.17-.12.4-.12.57 0c2.372 1.66 5.255 2.06 5.285 2.06c.25.03.43.25.43.5V8c0 5.06-5.615 6.9-5.855 6.98c-.05.02-.1.02-.15.02z");
}

</style>
