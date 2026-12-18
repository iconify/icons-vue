<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hbof9edgd.css';
import '../../css/d/dx4cwdvsn.css';
import '../../css/g/gas01mbse.css';
import '../../css/a/adc1ulbco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hbof9edgd"/><rect class="dx4cwdvsn"/><rect class="gas01mbse"/><path class="adc1ulbco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:low-code" /></template>
