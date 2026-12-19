<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r40hkhxxs.css';
import '../../css/n/nse2gjbxc.css';
import '../../css/n/nlfqqub6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r40hkhxxs"/><path class="nse2gjbxc"/><path class="nlfqqub6j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-broken" /></template>
