<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qmtlkpblz.css';
import '../../css/e/eos12hnvi.css';
import '../../css/i/imb1_vbcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qmtlkpblz"/><path class="eos12hnvi"/><path class="imb1_vbcb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:back-square-broken" /></template>
