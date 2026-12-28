<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="r9-vg5b5h"/><path class="ev8opxb3u"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:pha-background" /></template>
<style>
.ev8opxb3u {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M4 4h12.571v3.429H20V12h-3.429V7.429H7.43V12H4zm3.429 11.429h9.142V12H7.43zm0 0V20H4v-4.571z");
}

.ft5dv1b6b {
  fill: none;
}

.r9-vg5b5h {
  fill: var(--svg-color--d1ff52, #d1ff52);
  d: path("M24 0H0v24h24z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
