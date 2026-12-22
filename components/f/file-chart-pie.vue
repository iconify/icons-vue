<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/j/j2nt178kg.css';
import '../../css/p/p3y5ophhm.css';
import '../../css/s/s73ylbbjz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="j2nt178kg"/><path class="p3y5ophhm"/><path class="s73ylbbjz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:file-chart-pie" /></template>
