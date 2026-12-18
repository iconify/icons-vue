<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jzudmm2wh.css';
import '../../css/n/nfh7_qb-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jzudmm2wh"/><circle class="nfh7_qb-x"/><line x1="10.25" x2="10.25" y1="3.75" y2="8.25"/><line x1="13.75" x2="13.75" y1="4.5" y2="7.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:circuit" /></template>
