<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uavstsbod.css';
import '../../css/n/ndvehac9l.css';
import '../../css/m/mpmupos2x.css';
import '../../css/l/lbnarrbon.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uavstsbod"/><circle class="ndvehac9l"/><path class="mpmupos2x"/><circle class="lbnarrbon"/><line x1="10" x2="14" y1="10" y2="10"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:binoculars" /></template>
