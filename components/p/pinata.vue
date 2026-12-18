<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/atxxw0u6w.css';
import '../../css/g/g5iwqwb6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="atxxw0u6w"/><line x1="8.5" x2="8.5" y1="16" y2="20.5"/><line x1="16.25" x2="16.25" y1="16" y2="20.5"/><line x1="13.5" x2="13.5" y1="2.75" y2="10.5"/><path class="g5iwqwb6p"/><line x1="6.5" x2="18.5" y1="13.25" y2="13.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pinata" /></template>
