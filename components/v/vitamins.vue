<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/op30z3bsr.css';
import '../../css/d/dcrjjzb0c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="op30z3bsr"/><line x1="11.97" x2="7.03" y1="16.97" y2="12.03"/><path class="dcrjjzb0c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vitamins" /></template>
