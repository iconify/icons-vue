<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/ywj8u5yiz.css';
import '../../css/m/mpq9yab4s.css';
import '../../css/i/ipcu0pn0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ywj8u5yiz"/><path class="mpq9yab4s"/><path class="ipcu0pn0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:box-outline" /></template>
