<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="beaf9ac8r"/><path class="maqnzhbiz"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:bitbox-background" /></template>
<style>
.beaf9ac8r {
  fill: var(--svg-color--fff, #fff);
  d: path("M24 0H0v24h24z");
}

.ft5dv1b6b {
  fill: none;
}

.maqnzhbiz {
  fill: var(--svg-color--000, #000);
  d: path("M5 16.096v-3.715l3.123-1.29V5.303L11.226 4v9.501zm14 .032v-3.711l-3.123-1.295V5.336L12.775 4.04v9.493zM12.01 14.8l-6.209 2.61L12.005 20l6.226-2.604z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
