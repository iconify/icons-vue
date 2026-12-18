<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/h/hu8x4sbru.css';
import '../../css/m/m2bsvepas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="9.5" x2="9.5" y1="16.5" y2="7.5"/><path class="hu8x4sbru"/><line x1="14.5" x2="14.5" y1="7.5" y2="16.5"/><path class="m2bsvepas"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:swap-vertical-circle" /></template>
