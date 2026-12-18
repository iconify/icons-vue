<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pu4c23bji.css';
import '../../css/p/pdc5y4b1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pu4c23bji"/><rect class="pdc5y4b1j"/><line x1="17.5" x2="17.5" y1="15" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trackball" /></template>
