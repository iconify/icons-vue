<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ovrhtybcd.css';
import '../../css/o/oqlj82b1u.css';
import '../../css/l/l6il7sbga.css';
import '../../css/c/cxcd3v28b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ovrhtybcd"/><path class="oqlj82b1u"/><path class="l6il7sbga"/><path class="cxcd3v28b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:convert-shape-2" /></template>
