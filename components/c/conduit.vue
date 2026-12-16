<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="j3uby_y6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:conduit" /></template>
<style>
.j3uby_y6j {
  fill: none;
  stroke: currentColor;
  d: path("m39.049 21.367l-13.514.051a.447.447 0 0 1-.4-.65l7.47-14.625c.225-.44-.325-.864-.694-.536L8.654 26.274a.447.447 0 0 0 .293.78l12.337.105a.447.447 0 0 1 .404.629l-6.276 14.09c-.195.437.34.833.701.519l23.23-20.247a.447.447 0 0 0-.295-.783Z");
}

</style>
