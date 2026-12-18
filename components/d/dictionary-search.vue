<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zj7nqybvr.css';
import '../../css/q/qlh2ixeju.css';
import '../../css/s/s3yn4fbdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zj7nqybvr"/><path class="qlh2ixeju"/><line x1="10" x2="13" y1="10.5" y2="10.5"/><path class="s3yn4fbdc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dictionary-search" /></template>
