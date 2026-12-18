<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i2v7_zogq.css';
import '../../css/h/hmjg_vbjw.css';
import '../../css/p/ph0_3zbur.css';
import '../../css/m/mzwmaob_b.css';
import '../../css/o/onim4wb_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i2v7_zogq"/><path class="hmjg_vbjw"/><path class="ph0_3zbur"/><path class="mzwmaob_b"/><path class="onim4wb_b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:shuffle" /></template>
