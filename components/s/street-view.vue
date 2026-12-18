<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5g6cpb9d.css';
import '../../css/b/by-jsacqk.css';
import '../../css/w/w7d-w7bwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="b5g6cpb9d"/><path class="by-jsacqk"/><path class="w7d-w7bwc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:street-view" /></template>
