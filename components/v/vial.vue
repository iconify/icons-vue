<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mla6qacwj.css';
import '../../css/z/zhh72mbla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mla6qacwj"/><path class="zhh72mbla"/><line x1="8" x2="16" y1="12.25" y2="12.25"/><line x1="8" x2="16" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vial" /></template>
