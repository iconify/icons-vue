<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/jq6zxb9_e.css';
import '../../css/o/otal_lblj.css';
import '../../css/c/cbcb_iydf.css';
import '../../css/t/tp370bcfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGJQknBcNN" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="jq6zxb9_e"/><path class="otal_lblj"/></mask><g mask="url(#SVGJQknBcNN)"><path class="cbcb_iydf"/><path class="tp370bcfz"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shield-keyhole-filled" /></template>
