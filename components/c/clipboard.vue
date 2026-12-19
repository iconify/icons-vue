<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fo1d_6bwx.css';
import '../../css/x/xjk7mj0_v.css';
import '../../css/s/s-4bh2bgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fo1d_6bwx"/><path class="xjk7mj0_v"/><path class="s-4bh2bgk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:clipboard" /></template>
