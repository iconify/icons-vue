<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="y638e8b3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-contributing" /></template>
<style>
.y638e8b3t {
  fill: none;
  stroke: var(--svg-color--755838, #755838);
  stroke-width: var(--svg-stroke-width--1-871px, 1.871px);
  d: path("M11.663 4.794a5.255 5.255 0 0 0-5.255 5.255a5.255 5.255 0 0 0 5.255 5.255a5.255 5.255 0 0 0 5.254-5.255a5.255 5.255 0 0 0-5.254-5.255Zm0 10.51a8.402 11.203 0 0 0-8.402 11.2a8.402 11.203 0 0 0 .015.701h16.772a8.402 11.203 0 0 0 .016-.7a8.402 11.203 0 0 0-8.401-11.203zM21.817 4.83a4.4 4.4 0 0 0-3.195 1.376a5.24 5.24 0 0 1 1.716 3.883a5.24 5.24 0 0 1-.85 2.864a4.4 4.4 0 0 0 2.33.67a4.397 4.397 0 0 0 4.398-4.398a4.397 4.397 0 0 0-4.399-4.395zm-.55 9.298a7.473 9.963 0 0 0-2.72.695a8.402 11.203 0 0 1 5 9.893h5.18a7.473 9.963 0 0 0 .013-.623a7.473 9.963 0 0 0-7.472-9.965z");
}

</style>
