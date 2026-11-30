<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/q/qheotmmjp.css';
import '../../css/u/uzmr-7bpi.css';
import '../../css/v/vh846bbpd.css';
import '../../css/z/zistk-b0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGbo8fLeSz" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="qheotmmjp"/><path class="uzmr-7bpi"/></mask><g mask="url(#SVGbo8fLeSz)"><path class="vh846bbpd"/><path class="zistk-b0s"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-square-reply-filled" /></template>
