<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cjrz7vb4c.css';
import '../../css/x/x1spcrbuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cjrz7vb4c"/><line x1="12" x2="12" y1="3.5" y2="5.5"/><path class="x1spcrbuj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pomodoro" /></template>
