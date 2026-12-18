<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ywo_gf07i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="14" y1="6.5" y2="6.5"/><line x1="3.5" x2="20.5" y1="11" y2="11"/><path class="ywo_gf07i"/><line x1="3.5" x2="9" y1="15.5" y2="15.5"/><line x1="3.5" x2="16" y1="19.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:footnote" /></template>
