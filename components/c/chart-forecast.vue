<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/d/dyb1zb0pr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><path class="dyb1zb0pr"/><line x1="15.5" x2="16.5" y1="11.5" y2="10.5"/><line x1="18.5" x2="19.5" y1="8.5" y2="7.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-forecast" /></template>
