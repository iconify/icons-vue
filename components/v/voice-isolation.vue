<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lgqnzz1pa.css';
import '../../css/h/hnomd9d6o.css';
import '../../css/p/pczvanbqh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lgqnzz1pa"/><path class="hnomd9d6o"/><path class="pczvanbqh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:voice-isolation" /></template>
