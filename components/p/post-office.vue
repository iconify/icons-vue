<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fltni6byo.css';
import '../../css/x/xp-vsvbpo.css';
import '../../css/v/v4nbibcbg.css';
import '../../css/a/ad4wjizbu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fltni6byo"/><path class="xp-vsvbpo"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><rect class="v4nbibcbg"/><path class="ad4wjizbu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:post-office" /></template>
