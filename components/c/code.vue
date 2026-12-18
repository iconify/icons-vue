<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/z/z59met0gm.css';
import '../../css/k/kd_qu9bny.css';
import '../../css/j/jk3u1072r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="z59met0gm"/><path class="z59met0gm"/><path class="kd_qu9bny"/><path class="jk3u1072r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:code" /></template>
