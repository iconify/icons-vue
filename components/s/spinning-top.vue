<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w_ydivxhx.css';
import '../../css/n/ndyd_sqle.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w_ydivxhx"/><line x1="12" x2="12" y1="2.75" y2="6.75"/><path class="ndyd_sqle"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:spinning-top" /></template>
