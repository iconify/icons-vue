<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/aqmajtb-w.css';
import '../../css/m/minrlv4ho.css';
import '../../css/k/k01x3rcco.css';
import '../../css/b/b1bpc-bxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aqmajtb-w"/><path class="minrlv4ho"/><path class="k01x3rcco"/><path class="b1bpc-bxf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-expired-broken" /></template>
