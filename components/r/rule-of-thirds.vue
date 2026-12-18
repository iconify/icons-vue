<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z45kwnbwj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z45kwnbwj"/><line x1="9.5" x2="9.5" y1="3" y2="21"/><line x1="14.5" x2="14.5" y1="3" y2="21"/><line x1="3" x2="21" y1="9.5" y2="9.5"/><line x1="3" x2="21" y1="14.5" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rule-of-thirds" /></template>
