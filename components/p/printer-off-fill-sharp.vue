<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uz_a0cc6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:printer-off-fill-sharp" /></template>
<style>
.uz_a0cc6n {
  fill: currentColor;
  d: path("m2.707 1.293l20 20a.999.999 0 1 1-1.414 1.414L19 20.414V21a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-3H3a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1h1.586L1.293 2.707a.999.999 0 1 1 1.414-1.414M9 2h9a1 1 0 0 1 1 1v3h2a1 1 0 0 1 1 1v10c0 .206-.064.407-.182.575L10.243 6H17V4H9a1 1 0 0 1 0-2M7 18v2h10v-1.586L16.586 18Z");
}

</style>
