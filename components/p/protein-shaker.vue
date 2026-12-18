<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jbaxwsbqn.css';
import '../../css/f/fv0piaciw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jbaxwsbqn"/><path class="fv0piaciw"/><line x1="9.75" x2="12" y1="12.5" y2="12.5"/><line x1="9.75" x2="12" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:protein-shaker" /></template>
