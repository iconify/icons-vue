<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w_nx4vmtn.css';
import '../../css/f/f3vs9u1xr.css';
import '../../css/h/hpr52o2fi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w_nx4vmtn"/><circle class="f3vs9u1xr"/><path class="hpr52o2fi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:teapot" /></template>
