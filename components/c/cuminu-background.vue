<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="napp-hbwy"/><path class="z6t996b9u"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:cuminu-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.napp-hbwy {
  fill: var(--svg-color--ff1381, #ff1381);
  d: path("M24 0H0v24h24z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.z6t996b9u {
  fill: var(--svg-color--fff, #fff);
  d: path("m8.889 12l-3.556 2.223V9.778zm1.031-1.333l2.747-2.036l2.747 2.036l3.253-2.334l-6-4.333l-6 4.333zm0 2.666l2.747 2.036l2.747-2.036l3.253 2.334l-6 4.333l-6-4.333z");
}

</style>
