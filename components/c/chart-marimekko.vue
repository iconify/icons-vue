<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dau6xu-gm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dau6xu-gm"/><line x1="10.5" x2="10.5" y1="3" y2="21"/><line x1="15.5" x2="15.5" y1="3" y2="21"/><line x1="3" x2="10.5" y1="12.5" y2="12.5"/><line x1="10.5" x2="15.5" y1="8" y2="8"/><line x1="10.5" x2="15.5" y1="14.5" y2="14.5"/><line x1="15.5" x2="21" y1="11" y2="11"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-marimekko" /></template>
