<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="mumfproca"/><path class="na77l2-my"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:hbar-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mumfproca {
  fill: var(--svg-color--000, #000);
  d: path("M24 0H0v24h24z");
}

.na77l2-my {
  fill: var(--svg-color--fff, #fff);
  d: path("M19 20h-2.5v-4.5h-9V20H5V4h2.5v4.5h9V4H19zM7.5 13h9v-2h-9z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
