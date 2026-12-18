<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dg8d4nb8b.css';
import '../../css/h/h7_vxwwsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dg8d4nb8b"/><line x1="8" x2="6.25" y1="15.25" y2="20.75"/><line x1="16" x2="17.75" y1="15.25" y2="20.75"/><path class="h7_vxwwsc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:barbecue" /></template>
