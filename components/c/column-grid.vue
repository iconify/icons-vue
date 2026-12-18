<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="9" x2="9" y1="3" y2="6.5"/><line x1="9" x2="9" y1="10" y2="14"/><line x1="9" x2="9" y1="17.5" y2="21"/><line x1="15" x2="15" y1="3" y2="6.5"/><line x1="15" x2="15" y1="10" y2="14"/><line x1="15" x2="15" y1="17.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:column-grid" /></template>
