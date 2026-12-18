<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hlf2wnb7a.css';
import '../../css/z/zs3onljgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hlf2wnb7a"/><line x1="6.25" x2="6.25" y1="10" y2="13"/><line x1="17.75" x2="17.75" y1="10" y2="13"/><path class="zs3onljgc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:castle" /></template>
