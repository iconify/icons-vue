<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jtqlqxbvg.css';
import '../../css/i/ir6s3xbhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jtqlqxbvg"/><line x1="3.5" x2="14.5" y1="12" y2="12"/><path class="ir6s3xbhn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:log-in" /></template>
