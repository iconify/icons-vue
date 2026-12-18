<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hcjlwt-zw.css';
import '../../css/l/l53hzacnr.css';
import '../../css/t/teo73my1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hcjlwt-zw"/><circle class="l53hzacnr"/><path class="teo73my1q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:doll" /></template>
