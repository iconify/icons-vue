<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/t/t9a39bc_n.css';
import '../../css/w/wdkrbsktf.css';
import '../../css/y/y1gj6boyl.css';
import '../../css/n/nu-w0gzbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><line x1="5.5" x2="20.5" y1="17.5" y2="5.5"/><circle class="t9a39bc_n"/><circle class="wdkrbsktf"/><circle class="y1gj6boyl"/><circle class="nu-w0gzbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-trendline" /></template>
