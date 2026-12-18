<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gj3d46n_s.css';
import '../../css/f/frgmhjb5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gj3d46n_s"/><line x1="4" x2="10.5" y1="12.5" y2="6"/><path class="frgmhjb5f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:career-path" /></template>
