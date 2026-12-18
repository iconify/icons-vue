<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtum2dbvw.css';
import '../../css/z/zaw3utqzg.css';
import '../../css/q/qffnd510k.css';
import '../../css/x/xyr_tmbbr.css';
import '../../css/m/mc3_lppyc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rtum2dbvw"/><rect class="zaw3utqzg"/><path class="qffnd510k"/><circle class="xyr_tmbbr"/><circle class="mc3_lppyc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:oscilloscope" /></template>
