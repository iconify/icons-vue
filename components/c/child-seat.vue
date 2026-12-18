<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lxzz25ofp.css';
import '../../css/w/wym6vubyl.css';
import '../../css/q/q85zcbchq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lxzz25ofp"/><circle class="wym6vubyl"/><path class="q85zcbchq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:child-seat" /></template>
