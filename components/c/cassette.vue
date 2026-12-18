<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtum2dbvw.css';
import '../../css/u/u798lbctd.css';
import '../../css/l/lfpy78yzr.css';
import '../../css/w/wf1e7_b8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rtum2dbvw"/><circle class="u798lbctd"/><circle class="lfpy78yzr"/><path class="wf1e7_b8x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cassette" /></template>
