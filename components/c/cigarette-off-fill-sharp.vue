<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oncyn5bbt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cigarette-off-fill-sharp" /></template>
<style>
.oncyn5bbt {
  fill: currentColor;
  d: path("m3.707 1.293l19 19a.999.999 0 1 1-1.414 1.414L19.586 20H9v-6h4.586L2.293 2.707a.999.999 0 1 1 1.414-1.414m14.399 3.26a1 1 0 0 1 1.341-.447c.469.234.895.559 1.205.986c.299.411.473.898.473 1.408c0 1.089-.746 1.928-1.678 2.394c-.204.103-.572.338-.572.606s.368.503.572.606a.999.999 0 1 1-.894 1.788c-.932-.466-1.678-1.305-1.678-2.394s.746-1.928 1.678-2.394c.204-.103.572-.338.572-.606s-.368-.503-.572-.606a1 1 0 0 1-.447-1.341M7 14v6H3a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1Z");
}

</style>
