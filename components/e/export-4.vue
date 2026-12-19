<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ycd_3tmsn.css';
import '../../css/s/sgly_2jbe.css';
import '../../css/t/thqu6wrlm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ycd_3tmsn"/><path class="sgly_2jbe"/><path class="thqu6wrlm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:export-4" /></template>
