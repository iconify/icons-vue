<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/v/v7was8bsm.css';
import '../../css/l/lujkufbyc.css';
import '../../css/n/nrq3f6btn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="7.25" x2="10.25" y1="7.75" y2="6.5"/><line x1="16.75" x2="13.75" y1="7.75" y2="6.5"/><circle class="v7was8bsm"/><circle class="lujkufbyc"/><path class="nrq3f6btn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:worried" /></template>
