<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jinjv2aka.css';
import '../../css/o/obj7d1b6l.css';
import '../../css/f/f1u4icb4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jinjv2aka"/><path class="obj7d1b6l"/><path class="f1u4icb4b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:export-circle" /></template>
