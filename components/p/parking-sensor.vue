<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qd41ahbws.css';
import '../../css/v/vwovzbbdk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qd41ahbws"/><line x1="7.5" x2="16.5" y1="7" y2="7"/><line x1="7.5" x2="16.5" y1="11.75" y2="11.75"/><path class="vwovzbbdk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:parking-sensor" /></template>
