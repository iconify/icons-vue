<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m9ecpb3bt.css';
import '../../css/u/u5-uxtbcv.css';
import '../../css/n/nowwtabic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m9ecpb3bt"/><path class="u5-uxtbcv"/><path class="nowwtabic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-remove-twotone" /></template>
