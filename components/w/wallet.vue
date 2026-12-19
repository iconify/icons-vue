<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g56tfebny.css';
import '../../css/q/qhhzdqb4g.css';
import '../../css/n/nlfqqub6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g56tfebny"/><path class="qhhzdqb4g"/><path class="nlfqqub6j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet" /></template>
