<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';
import '../../css/p/pt5ulpbet.css';
import '../../css/t/tz3fl4bpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><line x1="8" x2="16" y1="11.5" y2="11.5"/><path class="pt5ulpbet"/><line x1="16" x2="8" y1="16.5" y2="16.5"/><path class="tz3fl4bpe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-transfer" /></template>
