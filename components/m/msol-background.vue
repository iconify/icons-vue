<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="t4ghkxpoo"/><path class="pa2ivlbwv"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:msol-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.pa2ivlbwv {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M6.824 6.354H20l-3.294 2.823H4zm.001 8.47H19.53l-2.813 2.823H4zm9.881-4.235L4 10.59l2.825 2.821H19.53z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.t4ghkxpoo {
  fill: var(--svg-color--308d8a, #308d8a);
  d: path("M24 0H0v24h24z");
}

</style>
