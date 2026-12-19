<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ipzejuxrp.css';
import '../../css/k/k7zt25_qs.css';
import '../../css/g/gclu2-bdk.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/q/qd5uemblr.css';
import '../../css/m/ma-o9_bpl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ipzejuxrp"/><path class="k7zt25_qs"/><path class="gclu2-bdk"/><g class="n52mgrb1s"><path class="qd5uemblr"/><path class="ma-o9_bpl"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:git-branch-twotone" /></template>
