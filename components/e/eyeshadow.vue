<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lyt2b1drn.css';
import '../../css/o/owbq7bbap.css';
import '../../css/m/mp7_w9ubh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lyt2b1drn"/><line x1="6.17" x2="5.45" y1="16.11" y2="17.97"/><line x1="10" x2="10" y1="16.81" y2="18.81"/><line x1="13.83" x2="14.55" y1="16.11" y2="17.97"/><path class="owbq7bbap"/><line x1="18.25" x2="21.25" y1="5.75" y2="2.75"/><path class="mp7_w9ubh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eyeshadow" /></template>
