<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ybxhqsjyl.css';
import '../../css/l/lloi2ryck.css';
import '../../css/x/xavonvb1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ybxhqsjyl"/><line x1="6.5" x2="6.5" y1="6.75" y2="10.25"/><line x1="10" x2="10" y1="3.5" y2="10.25"/><circle class="lloi2ryck"/><path class="xavonvb1n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:spellcheck" /></template>
