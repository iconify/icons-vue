<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qxqhe1z-t.css';
import '../../css/f/frzxj2bns.css';
import '../../css/o/oeorkhbon.css';
import '../../css/j/jl6n1ob-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qxqhe1z-t"/><line x1="5" x2="10" y1="11" y2="11"/><path class="frzxj2bns"/><line x1="3.5" x2="9.5" y1="19.5" y2="19.5"/><path class="oeorkhbon"/><line x1="20.5" x2="14.5" y1="19.5" y2="19.5"/><path class="jl6n1ob-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kerning" /></template>
