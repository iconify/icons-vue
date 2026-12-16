<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="h19e2pp0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:nextcloud-talk" /></template>
<style>
.h19e2pp0t {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M23.99 2.502c-11.852.055-21.446 9.649-21.5 21.5c-.012 11.858 9.591 21.48 21.449 21.49a21.47 21.47 0 0 0 11.2-3.14c2.64 1 8.56 4.16 10 2.82s-1.73-8-2.5-10.48c5.92-10.274 2.392-23.402-7.882-29.322A21.47 21.47 0 0 0 23.99 2.502m0 8.17c7.361 0 13.33 5.968 13.33 13.33s-5.969 13.33-13.33 13.33s-13.33-5.968-13.33-13.33c.038-7.346 5.983-13.292 13.33-13.33");
}

</style>
