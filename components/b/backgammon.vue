<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mrqc7nh_b.css';
import '../../css/u/u5_sxyb3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mrqc7nh_b"/><line x1="12" x2="12" y1="4" y2="20"/><path class="u5_sxyb3h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:backgammon" /></template>
