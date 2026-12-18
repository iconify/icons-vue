<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rjcx9_bvs.css';
import '../../css/d/dvbcgvbdh.css';
import '../../css/q/qu_xg1bkk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rjcx9_bvs"/><circle class="dvbcgvbdh"/><circle class="qu_xg1bkk"/><line x1="12" x2="12" y1="18" y2="21.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:birdhouse" /></template>
