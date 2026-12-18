<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fowo-6w1j.css';
import '../../css/s/s9-ocmbax.css';
import '../../css/i/i2ftt8zzr.css';
import '../../css/c/crn-y8zmw.css';
import '../../css/v/vh7bctbdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fowo-6w1j"/><path class="s9-ocmbax"/><path class="i2ftt8zzr"/><path class="crn-y8zmw"/><path class="vh7bctbdq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sort-horizontal-square" /></template>
