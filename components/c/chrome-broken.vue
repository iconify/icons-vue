<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/ptmyzmtfe.css';
import '../../css/w/we_qcx-bt.css';
import '../../css/r/ri2porsgb.css';
import '../../css/c/cb5rhkgto.css';
import '../../css/e/e-1gc11na.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ptmyzmtfe"/><path class="we_qcx-bt"/><path class="ri2porsgb"/><path class="cb5rhkgto"/><path class="e-1gc11na"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chrome-broken" /></template>
