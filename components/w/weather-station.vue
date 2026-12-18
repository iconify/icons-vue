<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ijq_2rbbp.css';
import '../../css/j/j2p15dbda.css';
import '../../css/w/wtnr1t2-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ijq_2rbbp"/><path class="j2p15dbda"/><line x1="15" x2="18" y1="8.5" y2="8.5"/><line x1="15" x2="17" y1="12.5" y2="12.5"/><path class="wtnr1t2-w"/><line x1="12" x2="12" y1="17.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:weather-station" /></template>
