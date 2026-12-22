<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="djy430b7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cabin-alt-fill-round" /></template>
<style>
.djy430b7o {
  fill: currentColor;
  d: path("M18 3v3.995l3.664 3.258A1 1 0 0 1 22 11H2c0-.286.122-.558.336-.747l6.342-5.638a5 5 0 0 1 6.644 0l.678.603V3a1 1 0 0 1 2 0M9 22a5 5 0 0 1-5-5v-4h16v4a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 22v-4a3 3 0 1 0-6 0Z");
}

</style>
