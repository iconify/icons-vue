<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/s/swn42ob8m.css';
import '../../css/i/ick8o1b-y.css';
import '../../css/w/wun_56ctm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="swn42ob8m"/><path class="ick8o1b-y"/><path class="wun_56ctm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:lamp-off" /></template>
