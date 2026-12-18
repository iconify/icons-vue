<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y_2tvxhnv.css';
import '../../css/y/y2lb_wb9b.css';
import '../../css/m/m1s1cqbpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y_2tvxhnv"/><circle class="y2lb_wb9b"/><path class="m1s1cqbpz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tags" /></template>
