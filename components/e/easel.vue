<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yqftlwbbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yqftlwbbo"/><line x1="12" x2="12" y1="2.75" y2="5.5"/><line x1="3.5" x2="20.5" y1="15.5" y2="15.5"/><line x1="7.5" x2="5.5" y1="15.5" y2="21"/><line x1="16.5" x2="18.5" y1="15.5" y2="21"/><line x1="12" x2="12" y1="15.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:easel" /></template>
