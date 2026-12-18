<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f4ljskb1i.css';
import '../../css/y/yd5prybti.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f4ljskb1i"/><line x1="10.5" x2="13.5" y1="7.5" y2="7.5"/><path class="yd5prybti"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-cabinet-lock" /></template>
