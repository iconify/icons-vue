<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ny4ybqbzc.css';
import '../../css/j/jljx_1btf.css';
import '../../css/a/ahoy17bma.css';
import '../../css/u/uhjzkac9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ny4ybqbzc"/><path class="jljx_1btf"/><path class="ahoy17bma"/><path class="uhjzkac9z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ranking-broken" /></template>
