<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pq7uqdzyy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pq7uqdzyy"/><line x1="8.25" x2="8.25" y1="3.5" y2="20.5"/><line x1="3" x2="13.5" y1="9.25" y2="9.25"/><line x1="3" x2="13.5" y1="14.75" y2="14.75"/><line x1="18.5" x2="18.5" y1="9.5" y2="14.5"/><line x1="16" x2="21" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-column-insert-right" /></template>
