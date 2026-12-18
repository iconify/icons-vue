<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fy0dhpela.css';
import '../../css/y/yqp-c9b1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fy0dhpela"/><path class="yqp-c9b1h"/><line x1="6.04" x2="17.96" y1="12.5" y2="12.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pitcher" /></template>
