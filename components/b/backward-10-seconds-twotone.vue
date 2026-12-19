<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hchfnscfc.css';
import '../../css/t/tk4h36tad.css';
import '../../css/i/i7y2axrpn.css';
import '../../css/n/nynow3arc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hchfnscfc"/><path class="tk4h36tad"/><path class="i7y2axrpn"/><path class="nynow3arc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:backward-10-seconds-twotone" /></template>
