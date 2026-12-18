<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cwerx5e0a.css';
import '../../css/q/qvbyqlb5q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="13" y1="5.5" y2="5.5"/><line x1="8.25" x2="8.25" y1="5.5" y2="19"/><path class="cwerx5e0a"/><path class="qvbyqlb5q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-rotate" /></template>
