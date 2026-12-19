<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wxdzdlbgb.css';
import '../../css/m/mp7wzum8k.css';
import '../../css/g/gcmb4cchy.css';
import '../../css/f/f-wl0qbaw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wxdzdlbgb"/><path class="mp7wzum8k"/><path class="gcmb4cchy"/><path class="f-wl0qbaw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:quote-down" /></template>
