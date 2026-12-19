<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/ghtrr0ben.css';
import '../../css/q/qq_tucyyr.css';
import '../../css/u/u-6l_2b2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ghtrr0ben"/><path class="qq_tucyyr"/><path class="u-6l_2b2d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:previous-broken" /></template>
