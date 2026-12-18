<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uqvgdgblf.css';
import '../../css/e/elqkzqbfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uqvgdgblf"/><line x1="12.5" x2="12.5" y1="3.5" y2="14.5"/><line x1="20" x2="4.5" y1="18.75" y2="18.75"/><path class="elqkzqbfh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-direction-rtl" /></template>
