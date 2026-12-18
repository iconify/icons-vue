<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/ri0-qobwu.css';
import '../../css/m/mzh-p02xq.css';
import '../../css/c/cce65b36h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ri0-qobwu"/><rect class="mzh-p02xq"/><rect class="cce65b36h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:layout-panel-left" /></template>
