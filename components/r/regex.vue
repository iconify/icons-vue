<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mvvp6eblo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mvvp6eblo"/><line x1="15.5" x2="15.5" y1="3.5" y2="13.5"/><line x1="11.17" x2="19.83" y1="6" y2="11"/><line x1="11.17" x2="19.83" y1="11" y2="6"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:regex" /></template>
