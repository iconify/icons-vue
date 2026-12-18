<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kj_g7_bka.css';
import '../../css/u/u3dxuoojt.css';
import '../../css/v/vuxzlesos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="kj_g7_bka"/><path class="u3dxuoojt"/><path class="vuxzlesos"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:compact-mirror" /></template>
