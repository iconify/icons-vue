<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qav1qubev.css';
import '../../css/p/pp985cbrb.css';
import '../../css/m/m425lfb8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="11" y1="11" y2="4"/><path class="qav1qubev"/><line x1="17.5" x2="17.5" y1="4" y2="13"/><path class="pp985cbrb"/><line x1="16" x2="4" y1="18" y2="18"/><path class="m425lfb8q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-random" /></template>
