<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/he3bxabep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="he3bxabep"/><line x1="6" x2="18" y1="10" y2="10"/><line x1="8" x2="7" y1="16.5" y2="20"/><line x1="12" x2="12" y1="16.5" y2="20.5"/><line x1="16" x2="17" y1="16.5" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:air-conditioner" /></template>
