<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lnmy3ubve.css';
import '../../css/c/cgo5e-bwh.css';
import '../../css/n/npexi2b6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lnmy3ubve"/><path class="cgo5e-bwh"/><path class="npexi2b6w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:minus-cirlce-broken" /></template>
