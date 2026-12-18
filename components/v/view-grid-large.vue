<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u_dm_gbvt.css';
import '../../css/q/qqsvnebuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="u_dm_gbvt"/><rect class="qqsvnebuz"/><line x1="3.5" x2="8" y1="19.5" y2="19.5"/><line x1="14.25" x2="18.75" y1="19.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:view-grid-large" /></template>
