<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="z9kc2sbfa"/><path class="tegfll09j"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:oxen-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

.tegfll09j {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M12 12L4 5.066h16zm0 0l-8 6.933h16z");
}

.z9kc2sbfa {
  fill: var(--svg-color--12c6ba, #12c6ba);
  d: path("M24 0H0v24h24z");
}

</style>
