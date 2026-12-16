<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="req-gxbqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:infrared" /></template>
<style>
.req-gxbqo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M4.995 16.51v17.4c0 1.08.363 1.8 1.09 2.18l15.3 8.29q1.09.436 1.09-.874v-17.4c0-1.08-.363-1.8-1.09-2.18l-15.3-8.29q-1.09-.436-1.09.873m38.01.001v17.4c0 1.08-.363 1.8-1.09 2.18l-15.3 8.29q-1.09.436-1.09-.874v-17.4c0-1.08.363-1.8 1.09-2.18l15.3-8.29q1.09-.436 1.09.873M7.545 13.01l15 7.86c.872.436 1.74.436 2.62 0l15-7.86q.654-.657 0-1.31l-15-7.86c-.872-.438-1.74-.438-2.62 0l-15 7.86q-.654.653 0 1.31");
}

</style>
