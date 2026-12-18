<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yksyuznly.css';
import '../../css/i/ij7_06bdh.css';
import '../../css/f/fm9u3ob9j.css';
import '../../css/j/jetb-7x9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="5.5" x2="5.5" y1="4" y2="21"/><path class="yksyuznly"/><line x1="10" x2="10" y1="4" y2="13"/><line x1="14.5" x2="14.5" y1="4" y2="13"/><line x1="5.5" x2="19" y1="8.5" y2="8.5"/><rect class="ij7_06bdh"/><rect class="fm9u3ob9j"/><rect class="jetb-7x9s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:finish-flag" /></template>
