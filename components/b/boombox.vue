<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/ml0u4gb2q.css';
import '../../css/m/mv8hm1bsq.css';
import '../../css/o/ojt_tlbyh.css';
import '../../css/k/kolcptjxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ml0u4gb2q"/><path class="mv8hm1bsq"/><circle class="ojt_tlbyh"/><circle class="kolcptjxe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:boombox" /></template>
