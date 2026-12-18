<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cntuz0mpr.css';
import '../../css/w/wq73vfb5v.css';
import '../../css/p/p825deb8z.css';
import '../../css/f/f7z5x_bhc.css';
import '../../css/n/nxobwlaew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cntuz0mpr"/><line x1="12" x2="7" y1="8" y2="5.5"/><line x1="12" x2="17" y1="8" y2="5.5"/><line x1="12" x2="12" y1="8" y2="12.5"/><path class="wq73vfb5v"/><line x1="7.5" x2="7.5" y1="13.75" y2="16"/><path class="p825deb8z"/><path class="f7z5x_bhc"/><path class="nxobwlaew"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:boxes-sync" /></template>
