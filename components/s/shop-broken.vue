<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nwrmdlcop.css';
import '../../css/i/imw62d2tn.css';
import '../../css/f/fc_rchsyr.css';
import '../../css/t/tb16z0bcp.css';
import '../../css/q/ql9pq62_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nwrmdlcop"/><path class="imw62d2tn"/><path class="fc_rchsyr"/><path class="tb16z0bcp"/><path class="ql9pq62_b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shop-broken" /></template>
