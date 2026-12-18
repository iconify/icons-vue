<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_1t9hbsm.css';
import '../../css/a/asr2s27ji.css';
import '../../css/t/tpqxt6bzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="3" y2="21"/><rect class="l_1t9hbsm"/><rect class="asr2s27ji"/><rect class="tpqxt6bzi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-bar-diverging" /></template>
