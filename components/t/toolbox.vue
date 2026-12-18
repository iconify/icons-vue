<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qtu1syx7m.css';
import '../../css/f/fkhi-cu6v.css';
import '../../css/b/bw4q-nbhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qtu1syx7m"/><path class="fkhi-cu6v"/><line x1="3" x2="10.25" y1="12.5" y2="12.5"/><line x1="13.75" x2="21" y1="12.5" y2="12.5"/><rect class="bw4q-nbhz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:toolbox" /></template>
