<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qpqrn7cnj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qpqrn7cnj"/><line x1="7" x2="17" y1="12" y2="12"/><line x1="12" x2="12" y1="6" y2="21"/><line x1="3" x2="21" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bundle" /></template>
