<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/idtrd_--x.css';
import '../../css/g/ghas9qadp.css';
import '../../css/s/srmdw2vfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="idtrd_--x"/><path class="ghas9qadp"/><path class="srmdw2vfw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-change" /></template>
