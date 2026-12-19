<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qe52kqb2d.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/p/pnjmg5k0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qe52kqb2d"/><path class="dc5vknbtb"/><path class="pnjmg5k0g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-2-broken" /></template>
