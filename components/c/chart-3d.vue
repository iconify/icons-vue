<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k0jgha3aw.css';
import '../../css/m/mxec7-drv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k0jgha3aw"/><path class="mxec7-drv"/><line x1="18" x2="20.5" y1="5.5" y2="3"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-3d" /></template>
