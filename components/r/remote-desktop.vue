<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vdiesguhg.css';
import '../../css/m/mna9j_beo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="vdiesguhg"/><line x1="12" x2="12" y1="16.5" y2="20.5"/><line x1="8" x2="16" y1="20.5" y2="20.5"/><path class="mna9j_beo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:remote-desktop" /></template>
