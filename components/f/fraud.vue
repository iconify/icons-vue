<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c15x03htj.css';
import '../../css/u/ubif27brx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="c15x03htj"/><line x1="2.5" x2="16.5" y1="10" y2="10"/><line x1="5.5" x2="8.5" y1="14" y2="14"/><line x1="19.75" x2="19.75" y1="5.5" y2="13"/><circle class="ubif27brx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fraud" /></template>
