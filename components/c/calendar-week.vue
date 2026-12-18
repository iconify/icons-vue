<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pxb3hvbsw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pxb3hvbsw"/><line x1="3" x2="21" y1="10" y2="10"/><line x1="8" x2="8" y1="3" y2="7"/><line x1="16" x2="16" y1="3" y2="7"/><line x1="3" x2="21" y1="13.5" y2="13.5"/><line x1="3" x2="21" y1="17.5" y2="17.5"/><line x1="7.5" x2="7.5" y1="13.5" y2="17.5"/><line x1="12" x2="12" y1="13.5" y2="17.5"/><line x1="16.5" x2="16.5" y1="13.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:calendar-week" /></template>
