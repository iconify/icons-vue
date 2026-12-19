<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/j/jy8l1_brl.css';
import '../../css/p/pe15wn1er.css';
import '../../css/s/s-ny6jwbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="jy8l1_brl"/><path class="pe15wn1er"/><path class="s-ny6jwbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:line-arrow-up-broken" /></template>
