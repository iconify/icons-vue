<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="em_xjobyx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-slash-fill" /></template>
<style>
.em_xjobyx {
  fill: currentColor;
  d: path("m4.482 3.068l-.775-.776A3 3 0 0 1 5 2h14a3 3 0 0 1 3 3v14c0 .448-.099.889-.292 1.293ZM18.586 20l1.707 1.708A3 3 0 0 1 19 22H5a3 3 0 0 1-3-3V5c0-.448.099-.889.292-1.293Z");
}

</style>
