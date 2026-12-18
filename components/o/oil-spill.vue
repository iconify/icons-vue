<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pplk_2bzn.css';
import '../../css/x/xzkp5oi-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pplk_2bzn"/><path class="xzkp5oi-l"/><line x1="8" x2="11" y1="18.75" y2="18.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:oil-spill" /></template>
