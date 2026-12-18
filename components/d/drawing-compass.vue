<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dk6s0gbmm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dk6s0gbmm"/><line x1="12" x2="12" y1="2.75" y2="4.25"/><line x1="11.26" x2="6.5" y1="7.59" y2="20.5"/><line x1="12.74" x2="17.5" y1="7.59" y2="20.5"/><line x1="8.9" x2="15.1" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:drawing-compass" /></template>
