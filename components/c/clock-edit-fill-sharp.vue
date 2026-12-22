<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b0s0y_s-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clock-edit-fill-sharp" /></template>
<style>
.b0s0y_s-d {
  fill: currentColor;
  d: path("m16.875 12.875l-4 4A3 3 0 0 0 12 19a1 1 0 0 1-1 1a9 9 0 1 1 9-9a1 1 0 0 1-1 1a3 3 0 0 0-2.125.875M12 7a1 1 0 0 0-2 0v4a1 1 0 0 0 1 1h3a1 1 0 0 0 0-2h-2Zm2 12c0-.265.105-.52.293-.707l4-4a1 1 0 0 1 1.414 0l2 2a1 1 0 0 1 0 1.414l-4 4A1 1 0 0 1 17 22h-2a1 1 0 0 1-1-1Z");
}

</style>
