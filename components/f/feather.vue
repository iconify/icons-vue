<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qgo7ns1vr.css';
import '../../css/p/pceskpb1f.css';
import '../../css/c/cpw2_5blw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qgo7ns1vr"/><path class="pceskpb1f"/><path class="cpw2_5blw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:feather" /></template>
