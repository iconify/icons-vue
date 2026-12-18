<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e_g6ugbsj.css';
import '../../css/t/t-psczbqj.css';
import '../../css/r/r5in_tbws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e_g6ugbsj"/><path class="t-psczbqj"/><path class="r5in_tbws"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:rainbow" /></template>
