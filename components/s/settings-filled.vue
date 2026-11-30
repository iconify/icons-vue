<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/t/tc2clpbyf.css';
import '../../css/x/xubsr4bwj.css';
import '../../css/p/py_jzccei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGhPzDUdfE" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="tc2clpbyf"/></mask><g mask="url(#SVGhPzDUdfE)"><path class="xubsr4bwj"/><path class="py_jzccei"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:settings-filled" /></template>
