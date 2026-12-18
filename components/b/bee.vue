<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y7qbk3b1q.css';
import '../../css/t/tc-11ccav.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y7qbk3b1q"/><path class="tc-11ccav"/><line x1="10" x2="10" y1="10.85" y2="19.15"/><line x1="14" x2="14" y1="10.85" y2="19.15"/><line x1="5.25" x2="2.75" y1="15" y2="15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bee" /></template>
