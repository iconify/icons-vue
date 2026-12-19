<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t_abq_bns.css';
import '../../css/w/wzwkz1bxe.css';
import '../../css/u/uhylgybmb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t_abq_bns"/><path class="wzwkz1bxe"/><path class="uhylgybmb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:augur-rep-broken" /></template>
