<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tpo3nlh4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tpo3nlh4c"/><line x1="12" x2="12" y1="3" y2="5"/><line x1="12" x2="12" y1="8.25" y2="10.25"/><line x1="12" x2="12" y1="13.75" y2="15.75"/><line x1="12" x2="12" y1="19" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flip-horizontal" /></template>
