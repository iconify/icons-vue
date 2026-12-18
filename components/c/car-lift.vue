<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cl101sb4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.75" x2="3.75" y1="4" y2="20.5"/><line x1="20.25" x2="20.25" y1="4" y2="20.5"/><line x1="3.75" x2="20.25" y1="20.5" y2="20.5"/><path class="cl101sb4b"/><line x1="3.75" x2="9.5" y1="14.5" y2="14.5"/><line x1="14.5" x2="20.25" y1="14.5" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:car-lift" /></template>
