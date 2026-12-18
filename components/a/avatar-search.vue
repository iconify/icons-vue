<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/f/fa_qduckq.css';
import '../../css/t/tvec0zbmn.css';
import '../../css/j/juzmctrzf.css';
import '../../css/b/by0vinbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="fa_qduckq"/><path class="tvec0zbmn"/><path class="juzmctrzf"/><path class="by0vinbrn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:avatar-search" /></template>
