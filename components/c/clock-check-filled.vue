<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/s/s2q32-m5e.css';
import '../../css/q/q9c77qbrl.css';
import '../../css/h/hwcs2oboj.css';
import '../../css/q/ql9w4rbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGApnwAeFg" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="s2q32-m5e"/></mask><g mask="url(#SVGApnwAeFg)"><path class="q9c77qbrl"/></g><path class="hwcs2oboj"/><path class="ql9w4rbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clock-check-filled" /></template>
