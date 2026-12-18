<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/o/os-b_tbbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="3" x2="21" y1="17.5" y2="17.5"/><line x1="6.5" x2="15" y1="10.25" y2="10.25"/><path class="os-b_tbbc"/><line x1="17.5" x2="17.5" y1="7" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tab-key" /></template>
