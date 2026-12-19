<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cbmi5lcmf.css';
import '../../css/q/qnuxru5vw.css';
import '../../css/o/oog5-uwbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cbmi5lcmf"/><path class="qnuxru5vw"/><path class="oog5-uwbe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:teacher-twotone" /></template>
