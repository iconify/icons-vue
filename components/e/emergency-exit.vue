<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ktv68h6lx.css';
import '../../css/l/lmuf-cb2a.css';
import '../../css/c/c7bo1wb4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ktv68h6lx"/><circle class="lmuf-cb2a"/><path class="c7bo1wb4p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:emergency-exit" /></template>
