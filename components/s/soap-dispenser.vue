<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f78gu6bsz.css';
import '../../css/a/al488qtpb.css';
import '../../css/c/cctomfqxj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="f78gu6bsz"/><path class="al488qtpb"/><line x1="12" x2="12" y1="8" y2="4.5"/><path class="cctomfqxj"/><line x1="6" x2="18" y1="14.5" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:soap-dispenser" /></template>
