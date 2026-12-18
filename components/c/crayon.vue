<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qgqs5wnyg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qgqs5wnyg"/><line x1="11.896" x2="16.139" y1="7.861" y2="12.104"/><line x1="7.3" x2="11.543" y1="12.457" y2="16.7"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:crayon" /></template>
