<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kl741l90m.css';
import '../../css/t/tdwpezbwh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kl741l90m"/><path class="tdwpezbwh"/><line x1="6.914" x2="11.722" y1="12.278" y2="17.086"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paint-tube" /></template>
