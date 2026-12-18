<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ytgzcnb6k.css';
import '../../css/u/umt09ib0y.css';
import '../../css/d/dxlfp7byf.css';
import '../../css/n/nts7uubhh.css';
import '../../css/k/k162fybum.css';
import '../../css/s/sbmxrzbio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ytgzcnb6k"/><path class="umt09ib0y"/><circle class="dxlfp7byf"/><circle class="nts7uubhh"/><circle class="k162fybum"/><circle class="sbmxrzbio"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-arc" /></template>
