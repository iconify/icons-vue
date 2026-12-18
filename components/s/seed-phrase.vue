<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtql1dblt.css';
import '../../css/q/quot51b-p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rtql1dblt"/><line x1="6" x2="10" y1="14.5" y2="14.5"/><line x1="14" x2="18" y1="14.5" y2="14.5"/><line x1="6" x2="10" y1="18" y2="18"/><line x1="14" x2="18" y1="18" y2="18"/><line x1="12" x2="12" y1="11" y2="7.5"/><path class="quot51b-p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:seed-phrase" /></template>
