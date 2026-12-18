<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t6fhtp0og.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t6fhtp0og"/><line x1="10.32" x2="5.45" y1="13.68" y2="18.55"/><line x1="14.18" x2="17.21" y1="6.79" y2="9.82"/><line x1="12.17" x2="15.19" y1="8.81" y2="11.83"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:soldering-iron" /></template>
