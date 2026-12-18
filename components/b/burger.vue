<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/daeufvbsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="daeufvbsj"/><line x1="8" x2="9" y1="7.25" y2="6.75"/><line x1="11.5" x2="12.5" y1="5.75" y2="5.75"/><line x1="15" x2="16" y1="6.75" y2="7.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:burger" /></template>
