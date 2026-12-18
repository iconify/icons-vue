<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gzf28abpz.css';
import '../../css/s/sjoqvebgh.css';
import '../../css/h/hdz1jouwe.css';
import '../../css/c/cpjetnbte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="gzf28abpz"/><path class="sjoqvebgh"/><circle class="hdz1jouwe"/><path class="cpjetnbte"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:debate" /></template>
