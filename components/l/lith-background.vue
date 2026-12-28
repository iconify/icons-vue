<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="etk2vsgif"/><path class="ola8u7a8t"/><path class="asa-xwbjg"/><path class="fwvmx67_s"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token-branded:lith-background" /></template>
<style>
.asa-xwbjg {
  fill: var(--svg-color--fff, #fff);
  d: path("M16.857 10.286a3.143 3.143 0 1 0 0-6.286a3.143 3.143 0 0 0 0 6.286");
}

.etk2vsgif {
  fill: var(--svg-color--e96036, #e96036);
  d: path("M24 0H0v24h24z");
}

.ft5dv1b6b {
  fill: none;
}

.fwvmx67_s {
  fill: var(--svg-color--000, #000);
  d: path("M7.143 20a3.143 3.143 0 1 0 0-6.286a3.143 3.143 0 0 0 0 6.286m9.714 0a3.143 3.143 0 1 0 0-6.286a3.143 3.143 0 0 0 0 6.286");
}

.ola8u7a8t {
  fill: var(--svg-color--000, #000);
  d: path("M7.143 10.286a3.143 3.143 0 1 0 0-6.286a3.143 3.143 0 0 0 0 6.286");
}

.t_ev7s-sv {
  d: path("M0 0h24v24H0z");
}

</style>
