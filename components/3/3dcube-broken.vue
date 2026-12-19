<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z9iqubbdo.css';
import '../../css/h/haemuoxkz.css';
import '../../css/l/lrj14zynt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z9iqubbdo"/><path class="haemuoxkz"/><path class="lrj14zynt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3dcube-broken" /></template>
