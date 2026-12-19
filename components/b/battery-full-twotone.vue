<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sa_ppxb3l.css';
import '../../css/m/mrcs0_b-i.css';
import '../../css/e/eca2w2s8y.css';
import '../../css/w/wq3rpzbev.css';
import '../../css/x/xtaeqzboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sa_ppxb3l"/><path class="mrcs0_b-i"/><path class="eca2w2s8y"/><path class="wq3rpzbev"/><path class="xtaeqzboq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:battery-full-twotone" /></template>
