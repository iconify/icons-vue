<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh_r08h_m.css';
import '../../css/m/mckc8v7bq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="nh_r08h_m"/><circle class="mckc8v7bq"/><line x1="8.25" x2="17.5" y1="15.25" y2="3.75"/><line x1="15.75" x2="6.5" y1="15.25" y2="3.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scissors" /></template>
