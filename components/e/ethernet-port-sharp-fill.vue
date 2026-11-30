<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="xt1-m_b8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:ethernet-port-sharp-fill" /></template>
<style>
.xt1-m_b8c {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M12 2L22 2C22.5523 2 23 2.4477 23 3L23 13C23 13.5523 22.5523 14 22 14L19 14L19 17C19 17.5523 18.5523 18 18 18L16 18L16 21C16 21.5523 15.5523 22 15 22L9 22C8.4477 22 8 21.5523 8 21L8 18L6 18C5.4477 18 5 17.5523 5 17L5 14L2 14C1.4477 14 1 13.5523 1 13L1 3C1 2.4477 1.4477 2 2 2ZM7 4L5 4L5 8L7 8ZM11 4L9 4L9 8L11 8ZM15 4L13 4L13 8L15 8ZM19 4L17 4L17 8L19 8Z");
}

</style>
