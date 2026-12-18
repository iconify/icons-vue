<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dau6xu-gm.css';
import '../../css/n/na36gqbvt.css';
import '../../css/t/t52m5hboi.css';
import '../../css/o/ofxol_b5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dau6xu-gm"/><circle class="na36gqbvt"/><rect class="t52m5hboi"/><circle class="ofxol_b5j"/><line x1="11.5" x2="17" y1="8" y2="8"/><line x1="11.5" x2="17" y1="12" y2="12"/><line x1="11.5" x2="15" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:map-legend" /></template>
