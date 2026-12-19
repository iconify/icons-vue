<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hzo300btg.css';
import '../../css/o/oilpl36ld.css';
import '../../css/f/fldn26bwk.css';
import '../../css/e/ezl5kobgh.css';
import '../../css/y/ypnanoegd.css';
import '../../css/h/hthqqd2bk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hzo300btg"/><path class="oilpl36ld"/><path class="fldn26bwk"/><path class="ezl5kobgh"/><path class="ypnanoegd"/><path class="hthqqd2bk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-tick-2-broken" /></template>
