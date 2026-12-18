<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o7d5wvbtb.css';
import '../../css/g/gqofybcqz.css';
import '../../css/j/jpkcszb1g.css';
import '../../css/s/shl40ob6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o7d5wvbtb"/><path class="gqofybcqz"/><circle class="jpkcszb1g"/><path class="shl40ob6g"/><line x1="14.75" x2="17" y1="12.75" y2="12.75"/><line x1="7" x2="17" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:resume" /></template>
