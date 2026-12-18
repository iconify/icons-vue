<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kfuh4bb3v.css';
import '../../css/h/hhov-gbog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kfuh4bb3v"/><line x1="12" x2="12" y1="8.5" y2="12"/><circle class="hhov-gbog"/><line x1="9.5" x2="7" y1="12" y2="21"/><line x1="14.5" x2="17" y1="12" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wire-stripper" /></template>
