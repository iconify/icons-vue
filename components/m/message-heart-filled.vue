<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/s/snf783bzl.css';
import '../../css/v/vh846bbpd.css';
import '../../css/z/zistk-b0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGijVWWdDH" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="snf783bzl"/></mask><g mask="url(#SVGijVWWdDH)"><path class="vh846bbpd"/><path class="zistk-b0s"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-heart-filled" /></template>
