<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uc2v2_0sq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-dotted-bulk-round" /></template>
<style>
.uc2v2_0sq {
  fill: currentColor;
  d: path("M12.01 2a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm-3 3a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2Zm6 0a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2Zm-9 3a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2Zm12 0a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Zm-15 3a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2ZM21 11a1 1 0 0 1 0 2h-.01a1 1 0 0 1 0-2ZM6.01 14a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2Zm12 0a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Zm-9 3a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2Zm6 0a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2Zm-3 3a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Z");
}

</style>
