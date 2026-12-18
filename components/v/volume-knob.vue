<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/c/c770yohlo.css';
import '../../css/g/gkwp87gro.css';
import '../../css/m/m_bf7_bva.css';
import '../../css/y/yk127xb-a.css';
import '../../css/o/ofy2o6fei.css';
import '../../css/a/ayxnm18un.css';
import '../../css/k/kidyotgju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><circle class="c770yohlo"/><path class="gkwp87gro"/><path class="m_bf7_bva"/><path class="yk127xb-a"/><path class="ofy2o6fei"/><path class="ayxnm18un"/><path class="kidyotgju"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:volume-knob" /></template>
