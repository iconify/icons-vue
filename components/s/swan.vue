<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bljted3fm.css';
import '../../css/o/otisg1b2p.css';
import '../../css/x/xn706lbij.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bljted3fm"/><path class="otisg1b2p"/><path class="xn706lbij"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:swan" /></template>
