<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vbs30mbob.css';
import '../../css/g/g0vhqbc9v.css';
import '../../css/w/wzxz80t2b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vbs30mbob"/><path class="g0vhqbc9v"/><path class="wzxz80t2b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-bold" /></template>
