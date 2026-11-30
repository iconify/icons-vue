<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m7q2kyb8w"/><path class="ayo73pbzj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="solar:restart-off-line-duotone" /></template>
<style>
.ayo73pbzj {
  d: path("M2 2L22 22");
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.m7q2kyb8w {
  d: path("M14.1211 8.04934H18.3637V3.80664M18.3645 8.05033L17.6574 7.34313C15.3243 5.01003 11.9086 4.41933 9.02734 5.57093M6.86505 6.86484C6.68585 7.01524 6.51165 7.17464 6.34315 7.34314C3.21895 10.4673 3.21895 15.5327 6.34315 18.6569C9.46735 21.781 14.5326 21.781 17.6568 18.6569C17.8253 18.4884 17.9848 18.3142 18.1351 18.1349M19.4297 15.9733C19.936 14.7065 20.1055 13.3365 19.9382 12.0005");
  opacity: var(--svg-opacity--0-5, 0.5);
}

</style>
