<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wpkomzb1p.css';
import '../../css/y/yfdhdplxj.css';
import '../../css/p/pksyf1qzz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wpkomzb1p"/><rect class="yfdhdplxj"/><path class="pksyf1qzz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:soccer-goal" /></template>
