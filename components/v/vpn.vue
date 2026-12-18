<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k6l9c_b_y.css';
import '../../css/d/d1coejbld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k6l9c_b_y"/><line x1="4.5" x2="19.5" y1="11" y2="11"/><path class="d1coejbld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vpn" /></template>
