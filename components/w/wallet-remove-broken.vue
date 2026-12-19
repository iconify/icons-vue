<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtf76ccgv.css';
import '../../css/f/f20zuk91b.css';
import '../../css/n/nlfqqub6j.css';
import '../../css/v/v6gj7fbjk.css';
import '../../css/s/sqe4gwbsb.css';
import '../../css/y/yar-jxbna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rtf76ccgv"/><path class="f20zuk91b"/><path class="nlfqqub6j"/><path class="v6gj7fbjk"/><path class="sqe4gwbsb"/><path class="yar-jxbna"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-remove-broken" /></template>
