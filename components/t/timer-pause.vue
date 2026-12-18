<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d7a-c2bem.css';
import '../../css/e/ej1jpccvk.css';
import '../../css/e/evd_udn_h.css';
import '../../css/b/bjjj0lbmb.css';
import '../../css/e/e2_ylyq3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d7a-c2bem"/><path class="ej1jpccvk"/><path class="evd_udn_h"/><path class="bjjj0lbmb"/><path class="e2_ylyq3o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:timer-pause" /></template>
