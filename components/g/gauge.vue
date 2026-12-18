<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h-l7nbcvx.css';
import '../../css/n/nxcjk5gco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h-l7nbcvx"/><circle class="nxcjk5gco"/><line x1="13.25" x2="16.5" y1="12.75" y2="9.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gauge" /></template>
