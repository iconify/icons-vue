<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vuh9-g83d.css';
import '../../css/q/qwo_2ccds.css';
import '../../css/r/ro9lmibbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vuh9-g83d"/><path class="qwo_2ccds"/><path class="ro9lmibbo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive" /></template>
