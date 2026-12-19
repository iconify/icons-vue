<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hji_avhuh.css';
import '../../css/i/i7h1_i5gy.css';
import '../../css/g/gm35nsbkc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hji_avhuh"/><path class="i7h1_i5gy"/><path class="gm35nsbkc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3square-broken" /></template>
