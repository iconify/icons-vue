<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kslt-tbno.css';
import '../../css/r/rhpnqub_l.css';
import '../../css/n/npexi2b6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kslt-tbno"/><path class="rhpnqub_l"/><path class="npexi2b6w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:litecoin-ltc-broken" /></template>
