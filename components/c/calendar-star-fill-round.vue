<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fjm_t1c_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-star-fill-round" /></template>
<style>
.fjm_t1c_w {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1.099A5.02 5.02 0 0 1 20.901 8H3.099A5.02 5.02 0 0 1 7 4.099V3a1 1 0 0 1 2 0Zm-6 6h18v7a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 22H8a5 5 0 0 1-5-5Zm11.001 10a.998.998 0 0 0 .985-1.164l-.248-1.493l1.302-1.303a.999.999 0 0 0-.565-1.697l-1.815-.259l-.766-1.531a.998.998 0 0 0-1.788 0l-.766 1.531l-1.815.259a1.001 1.001 0 0 0-.565 1.697l1.302 1.303l-.248 1.493a1 1 0 0 0 .392.968a1 1 0 0 0 1.041.09L12 19.118l1.553.776c.138.07.291.106.446.106Z");
}

</style>
