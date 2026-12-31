<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kgs_hub1j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-minus-corner-fill-sharp" /></template>
<style>
.kgs_hub1j {
  fill: currentColor;
  d: path("M20.618 7H3.382l1.724-3.447A1 1 0 0 1 6 3h12c.379 0 .725.214.894.553ZM21 13a1 1 0 0 1-1 1h-5a2.94 2.94 0 0 0-1.709.531a2.998 2.998 0 0 0-.281 4.72A1 1 0 0 1 12.347 21H4a1 1 0 0 1-1-1V9h18Zm0 3a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Z");
}

</style>
