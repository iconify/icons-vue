<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="cald596am"/><path class="osf49pmvr"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:odin-background" /></template>
<style>
.cald596am {
  fill: var(--svg-color--0c0c0c, #0c0c0c);
  d: path("M24 0H0v24h24z");
}

.ft5dv1b6b {
  fill: none;
}

.osf49pmvr {
  fill: var(--svg-color--fff, #fff);
  d: path("M17.256 18.015a7.986 7.986 0 0 1-11.27-11.27l3.02 3.019v5.23h5.23zm.759-.76a7.986 7.986 0 0 0-11.27-11.27l3.019 3.02h5.23v5.231z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
