<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/f/f0iv6m67t.css';
import '../../css/h/hhp-nkbrh.css';
import '../../css/x/xk5-zisvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="f0iv6m67t"/><path class="hhp-nkbrh"/><path class="xk5-zisvb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:scanner-device" /></template>
