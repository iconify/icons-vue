<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yclxgeble.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yclxgeble"/><line x1="14.5" x2="18" y1="7.5" y2="7.5"/><line x1="15.5" x2="18" y1="11" y2="11"/><line x1="6" x2="18" y1="14.5" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:beaker" /></template>
