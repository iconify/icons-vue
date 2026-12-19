<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qj3kt6bdj.css';
import '../../css/t/tipc3dipb.css';
import '../../css/h/hn1zjpbvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qj3kt6bdj"/><path class="tipc3dipb"/><path class="hn1zjpbvq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:link-3-broken" /></template>
