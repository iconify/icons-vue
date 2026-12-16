<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/tq1d9bqnd.css';
import '../../css/z/zwk8r-bbl.css';
import '../../css/d/dmd9ccbti.css';
import '../../css/i/ivjl83b6e.css';
import '../../css/s/seyjgb31m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="tq1d9bqnd wm-k"/><path class="wm-a zwk8r-bbl"/><path class="dmd9ccbti wm-shadow"/><path class="ivjl83b6e wm-k"/><path class="seyjgb31m wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:taco-engrave" /></template>
