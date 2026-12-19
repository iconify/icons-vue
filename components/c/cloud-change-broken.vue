<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oktgkxbyg.css';
import '../../css/h/humjqabpo.css';
import '../../css/g/ghas9qadp.css';
import '../../css/s/srmdw2vfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oktgkxbyg"/><path class="humjqabpo"/><path class="ghas9qadp"/><path class="srmdw2vfw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-change-broken" /></template>
