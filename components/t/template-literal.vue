<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/do8hbdbgy.css';
import '../../css/u/u5d1-3-fx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="do8hbdbgy"/><line x1="5.5" x2="5.5" y1="5" y2="7.5"/><line x1="5.5" x2="5.5" y1="16.5" y2="19"/><path class="u5d1-3-fx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:template-literal" /></template>
