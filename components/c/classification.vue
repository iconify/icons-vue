<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t88z8mbby.css';
import '../../css/v/va04j6ezz.css';
import '../../css/y/yxmpd4b0g.css';
import '../../css/z/z3th5vboi.css';
import '../../css/z/zb1a2kblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="t88z8mbby"/><line x1="12" x2="12" y1="6.25" y2="15.5"/><path class="va04j6ezz"/><circle class="yxmpd4b0g"/><rect class="z3th5vboi"/><path class="zb1a2kblm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:classification" /></template>
