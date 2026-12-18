<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zapwkmbew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="zapwkmbew"/><line x1="3.5" x2="20.5" y1="12" y2="12"/><line x1="7" x2="7" y1="6.25" y2="12"/><line x1="10" x2="10" y1="6.25" y2="12"/><line x1="12.75" x2="15.75" y1="12" y2="6.75"/><line x1="7" x2="7" y1="15.25" y2="21"/><line x1="10" x2="10" y1="15.25" y2="21"/><line x1="13" x2="13" y1="15.25" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bookshelf" /></template>
