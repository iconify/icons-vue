<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="uaq2iibrb"/><path class="scx87gbfr"/><path class="pvs8ll98b"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:elastos-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.pvs8ll98b {
  fill: var(--svg-color--fff, #fff);
  d: path("m16 11.726l-4 2.22l-4-2.22l-4 2.22l4 2.234l4 2.22l4-2.22l4-2.234z");
}

.scx87gbfr {
  fill: var(--svg-color--fff, #fff);
  d: path("m12 12.276l4-2.222l4-2.234l-4-2.22l-4 2.22L8 5.6L4 7.82l4 2.234z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.uaq2iibrb {
  fill: var(--svg-color--8530f1, #8530f1);
  d: path("M24 0H0v24h24z");
}

</style>
