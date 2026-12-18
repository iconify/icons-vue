<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t2wed9bqo.css';
import '../../css/f/fdckg7q0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="t2wed9bqo"/><line x1="9" x2="9" y1="13" y2="18.5"/><line x1="15" x2="15" y1="13" y2="18.5"/><path class="fdckg7q0o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-timeline" /></template>
