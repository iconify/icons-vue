<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vyccugbkl.css';
import '../../css/g/g7dnpyb2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vyccugbkl"/><line x1="7.5" x2="16.5" y1="12.5" y2="12.5"/><path class="g7dnpyb2m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:top-hat" /></template>
