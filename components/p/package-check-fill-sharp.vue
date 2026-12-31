<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xigemtbbk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-check-fill-sharp" /></template>
<style>
.xigemtbbk {
  fill: currentColor;
  d: path("M5.106 3.553A1 1 0 0 1 6 3h12c.379 0 .725.214.894.553L20.618 7H3.382ZM21 9v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V9Zm-10 6.586l-1.293-1.293a.999.999 0 1 0-1.414 1.414l2 2a1 1 0 0 0 1.414 0l4-4a.999.999 0 1 0-1.414-1.414Z");
}

</style>
