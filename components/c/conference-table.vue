<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ozar_wb6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ozar_wb6z"/><line x1="3.5" x2="3.5" y1="8.25" y2="10.75"/><line x1="3.5" x2="3.5" y1="13.25" y2="15.75"/><line x1="20.5" x2="20.5" y1="8.25" y2="10.75"/><line x1="20.5" x2="20.5" y1="13.25" y2="15.75"/><line x1="10.75" x2="13.25" y1="3" y2="3"/><line x1="10.75" x2="13.25" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:conference-table" /></template>
