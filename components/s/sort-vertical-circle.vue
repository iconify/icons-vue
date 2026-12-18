<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vd4cu32sh.css';
import '../../css/i/i_bv6-boj.css';
import '../../css/f/fo_vbgbmo.css';
import '../../css/m/mv4uvtbcm.css';
import '../../css/t/tl9ot-bao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vd4cu32sh"/><path class="i_bv6-boj"/><path class="fo_vbgbmo"/><path class="mv4uvtbcm"/><path class="tl9ot-bao"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sort-vertical-circle" /></template>
