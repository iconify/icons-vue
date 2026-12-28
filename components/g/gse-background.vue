<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="og6e7jbak"/><path class="woulzq4md"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:gse-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.og6e7jbak {
  fill: var(--svg-color--24abcd, #24abcd);
  d: path("M24 0H0v24h24z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.woulzq4md {
  fill: var(--svg-color--fff, #fff);
  d: path("M17 12a5.001 5.001 0 1 1-5-5V4a8 8 0 1 0 8 8zm0-3.5V12h-3.5V8.5zm0 0v-2h2v2z");
}

</style>
