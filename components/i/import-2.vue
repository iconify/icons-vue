<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lhyx2vbqt.css';
import '../../css/i/ib164qb-i.css';
import '../../css/o/ouo9rs0hc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lhyx2vbqt"/><path class="ib164qb-i"/><path class="ouo9rs0hc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:import-2" /></template>
