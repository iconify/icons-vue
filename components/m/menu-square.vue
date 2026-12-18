<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="7.5" x2="16.5" y1="8.5" y2="8.5"/><line x1="7.5" x2="16.5" y1="12" y2="12"/><line x1="7.5" x2="16.5" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:menu-square" /></template>
