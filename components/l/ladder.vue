<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="7.5" x2="6" y1="3" y2="21"/><line x1="16.5" x2="18" y1="3" y2="21"/><line x1="7.17" x2="16.83" y1="7" y2="7"/><line x1="6.75" x2="17.25" y1="12" y2="12"/><line x1="6.33" x2="17.67" y1="17" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ladder" /></template>
