<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ernyesb_l.css';
import '../../css/z/zzdnpccjb.css';
import '../../css/n/nrvmps7pg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ernyesb_l"/><path class="zzdnpccjb"/><path class="nrvmps7pg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:folder-favorite-broken" /></template>
