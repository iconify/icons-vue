<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mgyr7ibxh.css';
import '../../css/g/gor8febhn.css';
import '../../css/h/h-kmxoksz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mgyr7ibxh"/><path class="gor8febhn"/><path class="h-kmxoksz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-broken" /></template>
