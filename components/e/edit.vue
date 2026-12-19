<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/thqu6wrlm.css';
import '../../css/r/ry3iv-6lf.css';
import '../../css/c/c5k3abslx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="thqu6wrlm"/><path class="ry3iv-6lf"/><path class="c5k3abslx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:edit" /></template>
