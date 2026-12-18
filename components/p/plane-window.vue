<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/exg2k4cvw.css';
import '../../css/l/lwl8uqaob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="exg2k4cvw"/><path class="lwl8uqaob"/><line x1="8" x2="16" y1="10.5" y2="10.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:plane-window" /></template>
