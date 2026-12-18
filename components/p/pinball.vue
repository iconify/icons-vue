<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mx8haui6k.css';
import '../../css/y/yvz9c8brq.css';
import '../../css/i/ihkjtybdh.css';
import '../../css/u/u7aoll4do.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mx8haui6k"/><circle class="yvz9c8brq"/><circle class="ihkjtybdh"/><path class="u7aoll4do"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pinball" /></template>
