<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t0tawkb-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:kite-fill" /></template>
<style>
.t0tawkb-k {
  fill: currentColor;
  d: path("M13 8V2.469q.056.033.109.069l7.614 5.075q.24.16.42.387Zm-2-5.531V8H2.857a1.8 1.8 0 0 1 .42-.387l7.614-5.075A2 2 0 0 1 11 2.469M11 10v5a1 1 0 0 0 2 0v-5h8.311a1.8 1.8 0 0 1-.311.414L13.414 18a2 2 0 0 1-.383.3c.058.269.218.494.426.67c.427.36 1.002.551 1.536.685C16.29 19.979 17.669 20 19 20a1 1 0 0 1 0 2c-2.399 0-6.463-.087-7.679-2.57a3.1 3.1 0 0 1-.306-1.103a2 2 0 0 1-.429-.327L3 10.414A1.8 1.8 0 0 1 2.689 10Z");
}

</style>
