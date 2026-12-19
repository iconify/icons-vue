<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xucbutgcp.css';
import '../../css/r/rsdprm9bv.css';
import '../../css/m/m5izxujgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xucbutgcp"/><path class="rsdprm9bv"/><path class="m5izxujgs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:photoshop-broken" /></template>
