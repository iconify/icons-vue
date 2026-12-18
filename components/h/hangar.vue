<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d4tks0ass.css';
import '../../css/i/i6gvqv-wz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d4tks0ass"/><path class="i6gvqv-wz"/><line x1="10.25" x2="10.25" y1="13" y2="20.5"/><line x1="13.75" x2="13.75" y1="13" y2="20.5"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hangar" /></template>
