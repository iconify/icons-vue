<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="v5d505b1o"/><path class="yojegbi9m"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:meed-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.v5d505b1o {
  fill: var(--svg-color--e45c5c, #e45c5c);
  d: path("M24 0H0v24h24z");
}

.yojegbi9m {
  fill: var(--svg-color--fff, #fff);
  d: path("M8.606 16.121h-2.91V4h3.395l2.666 7.758L14.91 4h3.394v16h-2.91V9.333l-2.666 6.788h-1.94L8.607 9.333z");
}

</style>
