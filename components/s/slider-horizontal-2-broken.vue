<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m_4f5qb7u.css';
import '../../css/g/g62696bgb.css';
import '../../css/n/n409a9bhp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m_4f5qb7u"/><path class="g62696bgb"/><path class="n409a9bhp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-horizontal-2-broken" /></template>
