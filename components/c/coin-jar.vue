<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mdcpemi9x.css';
import '../../css/q/qgtb45bno.css';
import '../../css/i/ide5axbrv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mdcpemi9x"/><path class="qgtb45bno"/><circle class="ide5axbrv"/><line x1="12" x2="12" y1="13.75" y2="16.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coin-jar" /></template>
