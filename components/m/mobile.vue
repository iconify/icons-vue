<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l5iyl4vbg.css';
import '../../css/q/q8hrzrbjh.css';
import '../../css/f/fp3ltsh0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l5iyl4vbg"/><path class="q8hrzrbjh"/><path class="fp3ltsh0v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mobile" /></template>
