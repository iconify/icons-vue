<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/niguz0whj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="8.5" y2="20.5"/><path class="niguz0whj"/><line x1="5" x2="19" y1="4" y2="4"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-down-from-line" /></template>
