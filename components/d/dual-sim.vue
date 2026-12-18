<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rfelw5qjr.css';
import '../../css/q/qmyhzlbfb.css';
import '../../css/f/f87wa0bbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rfelw5qjr"/><rect class="qmyhzlbfb"/><path class="f87wa0bbs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dual-sim" /></template>
