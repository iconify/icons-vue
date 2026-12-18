<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f62kriesl.css';
import '../../css/b/ba4wpd33b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f62kriesl"/><line x1="7" x2="7" y1="14" y2="17.25"/><line x1="16" x2="16" y1="13" y2="3"/><line x1="11.67" x2="20.33" y1="10.5" y2="5.5"/><line x1="11.67" x2="20.33" y1="5.5" y2="10.5"/><path class="ba4wpd33b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:thermometer-snowflake" /></template>
