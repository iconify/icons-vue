<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/d/dy0h21b0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="7.24" x2="6.37" y1="9.25" y2="8.75"/><line x1="9.25" x2="8.75" y1="7.24" y2="6.37"/><line x1="12" x2="12" y1="6.5" y2="5.5"/><line x1="14.75" x2="15.25" y1="7.24" y2="6.37"/><line x1="16.76" x2="17.63" y1="9.25" y2="8.75"/><line x1="12" x2="14.87" y1="12" y2="7.9"/><circle class="k5cuun4bu"/><path class="dy0h21b0k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:barometer" /></template>
