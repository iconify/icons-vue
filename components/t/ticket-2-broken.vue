<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xj_rm1i2c.css';
import '../../css/u/u-swucced.css';
import '../../css/c/cglpky5rh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xj_rm1i2c"/><path class="u-swucced"/><path class="cglpky5rh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-2-broken" /></template>
