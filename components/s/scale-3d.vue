<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lj91eqtga.css';
import '../../css/z/zwo7l2bph.css';
import '../../css/x/xeunebc-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lj91eqtga"/><path class="zwo7l2bph"/><line x1="15" x2="20.5" y1="9" y2="3.5"/><path class="xeunebc-r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scale-3d" /></template>
