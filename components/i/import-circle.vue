<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jinjv2aka.css';
import '../../css/s/shus5ubbj.css';
import '../../css/v/vpb63ob7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jinjv2aka"/><path class="shus5ubbj"/><path class="vpb63ob7o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:import-circle" /></template>
