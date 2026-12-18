<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lh0nnqfbh.css';
import '../../css/j/j1-anqbom.css';
import '../../css/d/dqqydsjrg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lh0nnqfbh"/><rect class="j1-anqbom"/><rect class="dqqydsjrg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:running-track" /></template>
