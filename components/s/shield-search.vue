<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fnn2ncb7l.css';
import '../../css/g/gfe6ediqe.css';
import '../../css/w/wk0_gmb_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fnn2ncb7l"/><path class="gfe6ediqe"/><path class="wk0_gmb_j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shield-search" /></template>
