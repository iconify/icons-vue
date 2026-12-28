<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="mumfproca"/><path class="nxeaqlb0c"/><path class="q4rqiabhv"/><path class="i0w_lcl8b"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:dseth-background" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.i0w_lcl8b {
  fill: var(--svg-color--fff, #fff);
  d: path("M12 9.474v5.052l4.63-2.947z");
}

.mumfproca {
  fill: var(--svg-color--000, #000);
  d: path("M24 0H0v24h24z");
}

.nxeaqlb0c {
  fill: var(--svg-color--fff, #fff);
  d: path("m9.895 16.05l-4.63-2.786L9.894 20zm4.21 0l4.63-2.786L14.106 20zM12 9.684V4l-4.63 7.578z");
}

.q4rqiabhv {
  fill: var(--svg-color--fff, #fff);
  d: path("M12 9.473v5.052l-4.63-2.947zm0 .21V4l4.632 7.578z");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
