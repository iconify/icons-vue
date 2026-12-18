<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';
import '../../css/t/tn1wyebbj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><line x1="9.5" x2="9.5" y1="3" y2="12"/><line x1="9.5" x2="11.5" y1="5.25" y2="5.25"/><line x1="7.5" x2="9.5" y1="7.75" y2="7.75"/><line x1="9.5" x2="11.5" y1="10.25" y2="10.25"/><rect class="tn1wyebbj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-zip" /></template>
