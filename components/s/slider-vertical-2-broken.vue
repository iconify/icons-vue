<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zhs66acgm.css';
import '../../css/e/ecv3xmb4a.css';
import '../../css/d/deb93xm-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zhs66acgm"/><path class="ecv3xmb4a"/><path class="deb93xm-e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-vertical-2-broken" /></template>
