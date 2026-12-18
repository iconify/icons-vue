<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/f/fnu2wgb2z.css';
import '../../css/u/uy-05gbmi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="3" x2="21" y1="17.5" y2="17.5"/><path class="fnu2wgb2z"/><line x1="7.25" x2="10" y1="10" y2="10"/><path class="uy-05gbmi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fn-key" /></template>
