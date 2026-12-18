<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c5i_l2bjn.css';
import '../../css/d/dlo4rvbgk.css';
import '../../css/x/x55tbkbya.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c5i_l2bjn"/><path class="dlo4rvbgk"/><path class="x55tbkbya"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:arrow-bar-up-right" /></template>
