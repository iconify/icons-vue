<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lbwn68bil.css';
import '../../css/w/w002iybxv.css';
import '../../css/c/cl_p_cb4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lbwn68bil"/><path class="w002iybxv"/><path class="cl_p_cb4k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bookmark-broken" /></template>
