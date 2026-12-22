<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2lp36avw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inbox-fill-sharp" /></template>
<style>
.p2lp36avw {
  fill: currentColor;
  d: path("m2.064 11.649l3-8A1 1 0 0 1 6 3h12a1 1 0 0 1 .936.649l3 7.999v.001A1 1 0 0 1 22 12v8a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-8a1 1 0 0 1 .064-.351M17.307 5H6.693l-2.25 6H8c.265 0 .52.105.707.293L10.414 13h3.172l1.707-1.707A1 1 0 0 1 16 11h3.557Z");
}

</style>
