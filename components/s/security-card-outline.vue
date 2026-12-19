<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cvcyzq3jt.css';
import '../../css/z/zr7n8qbae.css';
import '../../css/p/p6g8s4b1d.css';
import '../../css/u/usvnf7men.css';
import '../../css/p/p25o1tulj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cvcyzq3jt"/><path class="zr7n8qbae"/><path class="p6g8s4b1d"/><path class="usvnf7men"/><path class="p25o1tulj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-card-outline" /></template>
