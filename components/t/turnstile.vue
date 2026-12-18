<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gediimb0q.css';
import '../../css/e/ecq_yd0yo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gediimb0q"/><line x1="5.5" x2="7.5" y1="10" y2="10"/><circle class="ecq_yd0yo"/><line x1="14.75" x2="20.75" y1="11" y2="11"/><line x1="12.13" x2="10.25" y1="12.52" y2="15.75"/><line x1="12.13" x2="10.25" y1="9.48" y2="6.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:turnstile" /></template>
