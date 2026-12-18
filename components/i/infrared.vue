<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/ry7n7vb5c.css';
import '../../css/h/hpk9s8kqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ry7n7vb5c"/><line x1="7" x2="17" y1="17" y2="17"/><path class="hpk9s8kqr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:infrared" /></template>
