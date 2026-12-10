<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bhej8qk_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:divider-horizontal-text-24-light" /></template>
<style>
.bhej8qk_h {
  fill: currentColor;
  d: path("M16.5 19a.5.5 0 0 1 0 1h-9a.5.5 0 0 1 0-1zm0-4a.5.5 0 0 1 0 1h-9a.5.5 0 0 1 0-1zm4-4a.5.5 0 0 1 0 1h-17a.5.5 0 0 1 0-1zm-4-4a.5.5 0 0 1 0 1h-9a.5.5 0 0 1 0-1zm0-4a.5.5 0 0 1 0 1h-9a.5.5 0 0 1 0-1z");
}

</style>
