<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="8.5" x2="8.5" y1="3.25" y2="20.75"/><line x1="15.5" x2="15.5" y1="3.25" y2="20.75"/><line x1="4.5" x2="19.5" y1="5" y2="5"/><line x1="4.5" x2="19.5" y1="9.67" y2="9.67"/><line x1="4.5" x2="19.5" y1="14.33" y2="14.33"/><line x1="4.5" x2="19.5" y1="19" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rail-track" /></template>
