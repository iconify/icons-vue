<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rit15jh4l.css';
import '../../css/e/e6m1jbc1y.css';
import '../../css/t/tcqamsbki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rit15jh4l"/><circle class="e6m1jbc1y"/><line x1="14.25" x2="18" y1="7.25" y2="7.25"/><path class="tcqamsbki"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:door-hanger" /></template>
