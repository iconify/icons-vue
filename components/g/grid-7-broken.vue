<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vzs3zzbns.css';
import '../../css/t/t9hobebzt.css';
import '../../css/c/c9wiuybfl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vzs3zzbns"/><path class="t9hobebzt"/><path class="c9wiuybfl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:grid-7-broken" /></template>
