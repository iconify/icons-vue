<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pg-5slb_b.css';
import '../../css/d/dxgsu15_a.css';
import '../../css/e/exzgzbbka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pg-5slb_b"/><path class="dxgsu15_a"/><path class="exzgzbbka"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:medal-star-broken" /></template>
