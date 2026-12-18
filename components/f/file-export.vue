<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vlydxd_ei.css';
import '../../css/l/lcgbj077i.css';
import '../../css/l/lzmhjxb-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vlydxd_ei"/><path class="lcgbj077i"/><line x1="10" x2="21" y1="15" y2="15"/><path class="lzmhjxb-d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-export" /></template>
