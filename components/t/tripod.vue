<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ltqreebsv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ltqreebsv"/><line x1="12" x2="12" y1="9" y2="12"/><line x1="12" x2="5.5" y1="12" y2="21"/><line x1="12" x2="18.5" y1="12" y2="21"/><line x1="12" x2="12" y1="12" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tripod" /></template>
