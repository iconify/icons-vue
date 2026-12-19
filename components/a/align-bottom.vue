<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wgkyi2b3y.css';
import '../../css/o/okqly-bxk.css';
import '../../css/s/snpzmv6mr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wgkyi2b3y"/><path class="okqly-bxk"/><path class="snpzmv6mr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:align-bottom" /></template>
