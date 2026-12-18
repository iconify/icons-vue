<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/chym7pn-p.css';
import '../../css/c/cubv_ibhf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="chym7pn-p"/><line x1="3" x2="9.5" y1="17" y2="17"/><path class="cubv_ibhf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wind-alert" /></template>
