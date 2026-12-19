<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k1h4gac-o.css';
import '../../css/d/d_ycp4b-s.css';
import '../../css/d/d05lbdbqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k1h4gac-o"/><path class="d_ycp4b-s"/><path class="k1h4gac-o"/><path class="d05lbdbqk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sidebar-bottom-broken" /></template>
