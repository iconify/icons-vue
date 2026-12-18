<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iuizjlb1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iuizjlb1q"/><line x1="15.79" x2="16.96" y1="10.4" y2="12.6"/><line x1="13.25" x2="10.75" y1="19.75" y2="19.75"/><line x1="7.04" x2="8.21" y1="12.6" y2="10.4"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:triangle-dashed" /></template>
