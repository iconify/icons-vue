<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ieh9_sbrp.css';
import '../../css/z/z9xy-ccne.css';
import '../../css/b/bu23znbcw.css';
import '../../css/y/yuphebb4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ieh9_sbrp"/><path class="z9xy-ccne"/><path class="bu23znbcw"/><path class="yuphebb4n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-broken" /></template>
