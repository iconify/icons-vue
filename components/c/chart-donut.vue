<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/o/o5__hii-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="o5__hii-l"/><line x1="12" x2="12" y1="7.5" y2="3"/><line x1="15.18" x2="18.36" y1="15.18" y2="18.36"/><line x1="7.77" x2="3.54" y1="13.54" y2="15.08"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-donut" /></template>
