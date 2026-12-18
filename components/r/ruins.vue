<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f6a2b45lj.css';
import '../../css/v/vq0f4qbcf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f6a2b45lj"/><line x1="3" x2="8.5" y1="8.5" y2="8.5"/><path class="vq0f4qbcf"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ruins" /></template>
