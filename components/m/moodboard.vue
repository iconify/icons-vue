<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/z/z_l0mv9-v.css';
import '../../css/d/d-u37lkcx.css';
import '../../css/t/ttpt4-ire.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><rect class="z_l0mv9-v"/><path class="d-u37lkcx"/><rect class="ttpt4-ire"/><line x1="6.5" x2="17.5" y1="15.5" y2="15.5"/><line x1="6.5" x2="12" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:moodboard" /></template>
