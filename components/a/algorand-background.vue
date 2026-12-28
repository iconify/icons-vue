<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="mumfproca"/><path class="v5u7aeapu"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:algorand-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mumfproca {
  fill: var(--svg-color--000, #000);
  d: path("M24 0H0v24h24z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.v5u7aeapu {
  fill: var(--svg-color--fff, #fff);
  d: path("m6.793 20l7.308-12.646l.88 3.273L9.57 20h2.77l3.513-6.083L17.494 20h2.482l-2.426-9.037l1.721-3.23h-2.52L15.677 4H13.26L4.024 20z");
}

</style>
