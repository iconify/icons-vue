<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xl9kykb9x.css';
import '../../css/o/ok219mbzl.css';
import '../../css/p/pct4wu7_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xl9kykb9x"/><rect class="ok219mbzl"/><line x1="12" x2="12" y1="7.5" y2="12"/><path class="pct4wu7_j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:org-chart-plus" /></template>
