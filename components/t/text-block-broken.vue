<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zicdxebcx.css';
import '../../css/c/cq3bkxb-u.css';
import '../../css/t/t--s3bbzz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zicdxebcx"/><path class="cq3bkxb-u"/><path class="t--s3bbzz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-block-broken" /></template>
