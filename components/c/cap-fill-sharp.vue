<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nmrbkccdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cap-fill-sharp" /></template>
<style>
.nmrbkccdo {
  fill: currentColor;
  d: path("M13 4v1.054A9.005 9.005 0 0 1 21 14v.409a17.99 17.99 0 0 0-18 0V14a9.006 9.006 0 0 1 8-8.946V4a1 1 0 0 1 2 0m9 13.509V20a1.002 1.002 0 0 1-1.424.906A20.2 20.2 0 0 0 12 19a20.2 20.2 0 0 0-8.576 1.906A1.002 1.002 0 0 1 2 20v-2.491a15.99 15.99 0 0 1 20 0");
}

</style>
