<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h2_fdacia.css';
import '../../css/v/vxgqtp5qn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h2_fdacia"/><path class="vxgqtp5qn"/><line x1="3.4" x2="5.65" y1="14.5" y2="15.5"/><line x1="20.6" x2="18.35" y1="14.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pajamas" /></template>
