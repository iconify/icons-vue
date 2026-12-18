<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yicd6nb6n.css';
import '../../css/c/cw0nzy8oz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="5.5" y2="5.5"/><path class="yicd6nb6n"/><path class="cw0nzy8oz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:line-break" /></template>
