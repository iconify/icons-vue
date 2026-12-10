<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="njiiqpmtg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:divider-horizontal-text-24-filled" /></template>
<style>
.njiiqpmtg {
  fill: currentColor;
  d: path("M16.5 19a1 1 0 1 1 0 2h-9a1 1 0 1 1 0-2zm0-4a1 1 0 1 1 0 2h-9a1 1 0 1 1 0-2zm3.5-4a1 1 0 1 1 0 2H4a1 1 0 1 1 0-2zm-3.5-4a1 1 0 1 1 0 2h-9a1 1 0 0 1 0-2zm0-4a1 1 0 1 1 0 2h-9a1 1 0 0 1 0-2z");
}

</style>
