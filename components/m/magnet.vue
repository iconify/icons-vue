<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rw4qb5qhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rw4qb5qhc"/><line x1="4" x2="8.5" y1="7.5" y2="7.5"/><line x1="15.5" x2="20" y1="7.5" y2="7.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:magnet" /></template>
