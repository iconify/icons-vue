<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vq5mhkbdz.css';
import '../../css/y/ye4g1rb6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vq5mhkbdz"/><path class="ye4g1rb6n"/><line x1="9.1" x2="4.25" y1="16" y2="8.5"/><line x1="2.75" x2="5.75" y1="9.5" y2="7.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:watering-can" /></template>
