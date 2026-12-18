<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/x/x4542lbfl.css';
import '../../css/v/v6eel0bwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="3" x2="21" y1="17.5" y2="17.5"/><path class="x4542lbfl"/><line x1="12.5" x2="7.25" y1="10.5" y2="5.25"/><path class="v6eel0bwm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:escape-key" /></template>
