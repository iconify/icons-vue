<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4beqhuef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="7.5" y2="16.5"/><path class="u4beqhuef"/><line x1="4" x2="20" y1="4" y2="4"/><line x1="4" x2="20" y1="20" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fit-height" /></template>
