<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="12.5" y2="21"/><line x1="12" x2="6.5" y1="12.5" y2="5"/><line x1="12" x2="17.5" y1="12.5" y2="5"/><line x1="7.5" x2="3.75" y1="12" y2="7"/><line x1="16.5" x2="20.25" y1="12" y2="7"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:antibody" /></template>
