<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="onmnlebrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols-light:beam-low-sharp" /></template>
<style>
.onmnlebrw {
  fill: currentColor;
  d: path("M4 15.344V8.637l15.877 1.01q.067.669.095 1.258Q20 11.495 20 12q0 .487-.028 1.076t-.095 1.259z");
}

</style>
