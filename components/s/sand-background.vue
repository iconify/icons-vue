<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="tgpvds9po"/><path class="szpzd3bnw"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:sand-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.szpzd3bnw {
  fill: var(--svg-color--fff, #fff);
  d: path("M18.5 9h-5V7.5h-3v3h6.433L18.5 12v6.359L16.933 20H7.12L5.5 18.359v-3.36h5v2h3v-3.5H7.08L5.5 12V5.642L7.119 4h9.814L18.5 5.641z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.tgpvds9po {
  fill: var(--svg-color--00aeef, #00aeef);
  d: path("M24 0H0v24h24z");
}

</style>
