<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pkxqlloxb.css';
import '../../css/o/o224uh4tz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pkxqlloxb"/><line x1="9" x2="15" y1="7.5" y2="7.5"/><line x1="9" x2="13" y1="11" y2="11"/><path class="o224uh4tz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:digital-signage" /></template>
