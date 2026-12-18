<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/re0ayr6yj.css';
import '../../css/k/k8my1uyzk.css';
import '../../css/j/j0a7pdblt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="re0ayr6yj"/><path class="k8my1uyzk"/><path class="j0a7pdblt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:directions" /></template>
