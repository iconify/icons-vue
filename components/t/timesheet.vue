<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vm6ei6gbi.css';
import '../../css/u/upu83lbfh.css';
import '../../css/i/iw372c3di.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vm6ei6gbi"/><circle class="upu83lbfh"/><path class="iw372c3di"/><line x1="7" x2="14" y1="7" y2="7"/><line x1="7" x2="12.5" y1="10.5" y2="10.5"/><line x1="7" x2="9.5" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:timesheet" /></template>
