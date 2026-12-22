<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aqfs9csgr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-dotted-fill-round" /></template>
<style>
.aqfs9csgr {
  fill: currentColor;
  d: path("M12.01 2a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm-4.5 1.206a1 1 0 1 1 0 2H7.5a1 1 0 0 1 0-2Zm9 0a1 1 0 1 1 0 2h-.01a1 1 0 0 1 0-2ZM4.216 6.5a1 1 0 0 1 0 2h-.01a1 1 0 1 1 0-2Zm15.588 0a1 1 0 1 1 0 2h-.01a1 1 0 0 1 0-2ZM3.01 11a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2ZM21 11a1 1 0 0 1 0 2h-.01a1 1 0 0 1 0-2ZM4.216 15.5a1 1 0 0 1 0 2h-.01a1 1 0 1 1 0-2Zm15.588 0a1 1 0 1 1 0 2h-.01a1 1 0 0 1 0-2ZM7.51 18.794a1 1 0 0 1 0 2H7.5a1 1 0 1 1 0-2Zm9 0a1 1 0 0 1 0 2h-.01a1 1 0 1 1 0-2ZM12.01 20a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Z");
}

</style>
