<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gxgwau30q.css';
import '../../css/y/yc-qfwyik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gxgwau30q"/><path class="yc-qfwyik"/><line x1="9.25" x2="9.25" y1="4.27" y2="18.27"/><line x1="14.75" x2="14.75" y1="5.73" y2="19.73"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:warp" /></template>
