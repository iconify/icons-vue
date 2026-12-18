<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fo0zoj3dt.css';
import '../../css/s/s49wpp4di.css';
import '../../css/f/ft4v4sbye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fo0zoj3dt"/><path class="s49wpp4di"/><path class="ft4v4sbye"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:smart-ring" /></template>
