<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/p/pgx5v6bne.css';
import '../../css/e/e8tkabp9z.css';
import '../../css/l/lnjub1b_g.css';
import '../../css/g/g5lqa5_oe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="pgx5v6bne"/><path class="e8tkabp9z"/><path class="lnjub1b_g"/><path class="g5lqa5_oe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-send" /></template>
