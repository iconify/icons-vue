<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/idtrd_--x.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/g/ghas9qadp.css';
import '../../css/s/srmdw2vfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="idtrd_--x"/><g class="n52mgrb1s"><path class="ghas9qadp"/><path class="srmdw2vfw"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-change-twotone" /></template>
