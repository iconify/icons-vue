<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jyliaqtnz.css';
import '../../css/l/l200w8bhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="7" y2="7"/><path class="jyliaqtnz"/><line x1="4" x2="20" y1="17" y2="17"/><path class="l200w8bhw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-right" /></template>
