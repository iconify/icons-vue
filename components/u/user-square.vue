<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f64vrwblw.css';
import '../../css/u/ub43kfjgk.css';
import '../../css/f/fowo-6w1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f64vrwblw"/><path class="ub43kfjgk"/><path class="fowo-6w1j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:user-square" /></template>
