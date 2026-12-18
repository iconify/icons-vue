<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/to6na-m5z.css';
import '../../css/x/xb91asgfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="to6na-m5z"/><line x1="5.75" x2="5.75" y1="12.5" y2="17"/><line x1="9.75" x2="9.75" y1="12.5" y2="17"/><path class="xb91asgfg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bank-check" /></template>
