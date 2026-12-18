<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wo2aidtjj.css';
import '../../css/c/ctpk8ac1o.css';
import '../../css/g/gg6rpzbil.css';
import '../../css/s/s4yydeyec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wo2aidtjj"/><path class="ctpk8ac1o"/><path class="gg6rpzbil"/><path class="s4yydeyec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:search-status" /></template>
