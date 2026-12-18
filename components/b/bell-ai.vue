<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/l/lzstw_b-r.css';
import '../../css/v/v7p_fjw5q.css';
import '../../css/f/fq6_n3b8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="lzstw_b-r"/><path class="v7p_fjw5q"/><path class="fq6_n3b8y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bell-ai" /></template>
