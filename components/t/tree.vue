<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t4zukubrc.css';
import '../../css/t/t4zjacc9g.css';
import '../../css/w/wcfaz7lnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t4zukubrc"/><path class="t4zjacc9g"/><path class="wcfaz7lnl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tree" /></template>
