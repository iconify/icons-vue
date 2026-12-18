<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e40daxjcb.css';
import '../../css/g/gt3pazb7c.css';
import '../../css/d/dqbtaxb9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="e40daxjcb"/><rect class="gt3pazb7c"/><rect class="dqbtaxb9m"/><line x1="3.5" x2="7.5" y1="16" y2="16"/><line x1="10" x2="14" y1="11.5" y2="11.5"/><line x1="16.5" x2="20.5" y1="14.5" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-bar-stacked" /></template>
