<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tc_4wufxh.css';
import '../../css/z/zqqjo_b2a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tc_4wufxh"/><path class="zqqjo_b2a"/><line x1="9.5" x2="14.5" y1="11.25" y2="11.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:backpack" /></template>
