<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nowjydbmh.css';
import '../../css/w/wzb-jhb3z.css';
import '../../css/u/u163qbcte.css';
import '../../css/m/mzhonbc1w.css';
import '../../css/j/jl3h66bgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nowjydbmh"/><path class="wzb-jhb3z"/><path class="u163qbcte"/><path class="mzhonbc1w"/><path class="jl3h66bgi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:rotate-3d" /></template>
