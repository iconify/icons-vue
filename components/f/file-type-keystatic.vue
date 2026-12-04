<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<g clip-path="url(#SVG7Ay9tiIg)" transform="translate(2 2)scale(.175)" class="ft5dv1b6b"><path class="icdd6ab-w"/><path fill="url(#SVG32OUqcMC)" class="u_6sxubwe"/></g><defs><linearGradient id="SVG32OUqcMC" x1="10" x2="100" y1="90" y2="70" gradientUnits="userSpaceOnUse"><stop offset="0" class="a9ynik0-b"/><stop offset="1" class="d9ofppbqf"/></linearGradient><clipPath id="SVG7Ay9tiIg"><path class="idjx_g2tp"/></clipPath></defs>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-keystatic" /></template>
<style>
.a9ynik0-b {
  stop-color: var(--svg-color--252524, #252524);
}

.d9ofppbqf {
  stop-color: var(--svg-color--d2d2d2, #d2d2d2);
}

.ft5dv1b6b {
  fill: none;
}

.icdd6ab-w {
  fill: var(--svg-color--d2d2d2, #d2d2d2);
  d: path("M100 0L10 90l60 30zM60 160l90-90l-60-30z");
}

.idjx_g2tp {
  fill: var(--svg-color--fff, #fff);
  d: path("M0 0h160v160H0z");
}

.u_6sxubwe {
  d: path("M90 40L10 90l60 30z");
}

</style>
