<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s00636b2j.css';
import '../../css/j/jgq1p2b-z.css';
import '../../css/m/m_6991b2j.css';
import '../../css/u/u5doo6orm.css';
import '../../css/y/yf-m1bboi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s00636b2j"/><path class="jgq1p2b-z"/><circle class="m_6991b2j"/><circle class="u5doo6orm"/><path class="yf-m1bboi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rafting" /></template>
