<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/ta0tjobdr.css';
import '../../css/r/rzpg6dbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ta0tjobdr"/><line x1="9.75" x2="9.75" y1="13.5" y2="17"/><path class="rzpg6dbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:basket-x" /></template>
