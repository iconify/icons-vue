<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/o/o1auiebuz.css';
import '../../css/k/k2x1mv1pr.css';
import '../../css/n/nnfr4q1ed.css';
import '../../css/e/e1dc4kxno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGir5PLbWN" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="o1auiebuz"/><path class="k2x1mv1pr"/></mask><g mask="url(#SVGir5PLbWN)"><path class="nnfr4q1ed"/><path class="e1dc4kxno"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bookmark-plus-filled" /></template>
