<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="s1w6blbfb"/><path class="qg3mugb9c"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:ardr-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.qg3mugb9c {
  fill: var(--svg-color--fff, #fff);
  d: path("m11.904 14.136l1.416 1.835L9.2 18.75zM12 5.25l2.184 3.55l-5.824 9.95H4zm0 7.814l2.912-2.128L20 18.75h-3.632z");
}

.s1w6blbfb {
  fill: var(--svg-color--3c87c7, #3c87c7);
  d: path("M24 0H0v24h24z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
