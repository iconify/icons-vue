<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-zw-sk-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shoe-fill-sharp" /></template>
<style>
.q-zw-sk-n {
  fill: currentColor;
  d: path("M11.12 6.465L8.293 9.293a.999.999 0 1 0 1.414 1.414l2.956-2.956l1.73 1.442l-3.1 3.1a.999.999 0 1 0 1.414 1.414l3.519-3.519c1.855.347 4.1.985 5.172 2.665c.409.642.602 1.389.602 2.147v3a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V7a1.002 1.002 0 0 1 1.707-.707c.545.544 1.342 1.193 2.169 1.09c.96-.121 1.798-1.198 2.292-1.938a1 1 0 0 1 1.472-.213Z");
}

</style>
