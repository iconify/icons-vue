<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="h1lhfjjac"/><path class="m5p6c8_ni"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:optopia-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.h1lhfjjac {
  fill: var(--svg-color--ff1a2d, #ff1a2d);
  d: path("M24 0H0v24h24z");
}

.m5p6c8_ni {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M9.616 15.212a4 4 0 1 1 4.384.253v-.794l-3.584 2.11v1.736l-.8.8zm.8.64L14 13.743V9.808l-3.584 2.113zM20 12a8 8 0 1 1-16 0a8 8 0 0 1 16 0");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
