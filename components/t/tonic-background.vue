<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path fill="url(#SVGvewCrcrF)" class="r4i437pya"/><path class="c7s27tzoa"/></g><defs><linearGradient id="SVGvewCrcrF" x1="12" x2="12" y1="4" y2="20" gradientUnits="userSpaceOnUse"><stop class="dsv9qhbgl"/><stop offset="1" class="o53tdccfe"/></linearGradient><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:tonic-background" /></template>
<style>
.c7s27tzoa {
  fill: var(--svg-color--fff, #fff);
  d: path("M4.533 4h9.6v4.267h-9.6zM15.2 4h4.266v4.267H15.2zm-1.067 5.333H9.866V20h4.267z");
}

.dsv9qhbgl {
  stop-color: var(--svg-color--000d34, #000d34);
}

.ft5dv1b6b {
  fill: none;
}

.o53tdccfe {
  stop-color: var(--svg-color--42243d, #42243d);
}

.r4i437pya {
  d: path("M24 0H0v24h24z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
