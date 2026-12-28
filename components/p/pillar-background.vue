<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="agix0bcxn"/><path class="nyvdh3bby"/><path class="lqrp8i-lb"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:pillar-background" /></template>
<style>
.agix0bcxn {
  fill: var(--svg-color--9601d9, #9601d9);
  d: path("M24 0H0v24h24z");
}

.ft5dv1b6b {
  fill: none;
}

.lqrp8i-lb {
  fill: var(--svg-color--fff, #fff);
  d: path("M10.473 6H6.4v4h4.073z");
}

.nyvdh3bby {
  fill: var(--svg-color--fff, #fff);
  d: path("M9.454 20L6.4 17v-3h8.145V4L17.6 7v10H9.454z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
