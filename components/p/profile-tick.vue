<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lbl1ubbix.css';
import '../../css/l/l_mm-cbxh.css';
import '../../css/n/nowwtabic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lbl1ubbix"/><path class="l_mm-cbxh"/><path class="nowwtabic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-tick" /></template>
