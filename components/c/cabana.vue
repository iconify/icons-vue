<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vxz2d--ln.css';
import '../../css/q/qswe5bc6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vxz2d--ln"/><line x1="5" x2="5" y1="10" y2="20.5"/><line x1="19" x2="19" y1="10" y2="20.5"/><path class="qswe5bc6v"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cabana" /></template>
