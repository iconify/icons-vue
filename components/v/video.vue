<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lomiqkblr.css';
import '../../css/g/gor8febhn.css';
import '../../css/q/q0c4ilbce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lomiqkblr"/><path class="gor8febhn"/><path class="q0c4ilbce"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video" /></template>
