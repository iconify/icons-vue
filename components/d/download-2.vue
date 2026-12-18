<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/d/dt6-2sawq.css';
import '../../css/y/yp5we7iam.css';
import '../../css/h/hmyep1bvo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="dt6-2sawq"/><path class="yp5we7iam"/><path class="hmyep1bvo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:download-2" /></template>
