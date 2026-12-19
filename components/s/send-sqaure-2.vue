<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/s/s1cow5emb.css';
import '../../css/t/tu5tj9cab.css';
import '../../css/p/pjw5klbkg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="s1cow5emb"/><path class="tu5tj9cab"/><path class="pjw5klbkg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:send-sqaure-2" /></template>
