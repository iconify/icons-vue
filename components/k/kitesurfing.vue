<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mid7zccim.css';
import '../../css/v/vcu02ibun.css';
import '../../css/e/e6d13mbxy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mid7zccim"/><circle class="vcu02ibun"/><path class="e6d13mbxy"/><line x1="11.5" x2="20.75" y1="20.25" y2="18.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kitesurfing" /></template>
