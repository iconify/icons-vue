<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rj-fbyb4g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rj-fbyb4g"/><line x1="6.5" x2="17.5" y1="10" y2="10"/><line x1="6.5" x2="17.5" y1="13.5" y2="13.5"/><line x1="6.5" x2="13.5" y1="17" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:popover" /></template>
