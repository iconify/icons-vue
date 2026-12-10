<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="rzf63ugsm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:table-column-add-20-regular" /></template>
<style>
.rzf63ugsm {
  fill: currentColor;
  d: path("M14.5 10a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9m-3.499-7a2 2 0 0 1 2 2L13 9.208a5.5 5.5 0 0 0-1 .393L12.001 8h-4L8 12h1.602a5.5 5.5 0 0 0-.394 1H8v2a1 1 0 0 0 1 1h.208q.149.524.394 1H9a2 2 0 0 1-2-2l.001-10a2 2 0 0 1 2-2zm3.499 9a.5.5 0 0 0-.5.5V14h-1.5a.5.5 0 0 0 0 1H14v1.5a.5.5 0 0 0 1 0V15h1.5a.5.5 0 0 0 0-1H15v-1.5a.5.5 0 0 0-.5-.5M9.001 4a1 1 0 0 0-1 1v2h4V5a1 1 0 0 0-1-1z");
}

</style>
