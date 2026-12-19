<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gix5jsbvl.css';
import '../../css/m/mri6lwfqj.css';
import '../../css/r/redy32jsa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gix5jsbvl"/><path class="mri6lwfqj"/><path class="redy32jsa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:filter-tick-broken" /></template>
