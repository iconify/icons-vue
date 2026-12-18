<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cx_ze-ylr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cx_ze-ylr"/><line x1="12" x2="12" y1="12.5" y2="20.5"/><line x1="12" x2="12" y1="3" y2="7"/><line x1="7.09" x2="4.63" y1="8.56" y2="6.84"/><line x1="16.91" x2="19.37" y1="8.56" y2="6.84"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:learning" /></template>
