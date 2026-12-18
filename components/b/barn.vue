<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tfvu1gbxu.css';
import '../../css/z/zw8c3kkna.css';
import '../../css/z/zp9b_ecay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tfvu1gbxu"/><path class="zw8c3kkna"/><rect class="zp9b_ecay"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:barn" /></template>
