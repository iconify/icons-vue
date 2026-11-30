<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/x/x7_x56b4n.css';
import '../../css/g/g-u6wpb6w.css';
import '../../css/m/mbz4duvjr.css';
import '../../css/q/ql9w4rbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGR19LMdAc" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="x7_x56b4n"/></mask><g mask="url(#SVGR19LMdAc)"><path class="g-u6wpb6w"/></g><path class="mbz4duvjr"/><path class="ql9w4rbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mail-check-filled" /></template>
