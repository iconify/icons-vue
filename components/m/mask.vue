<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dkxfsqvyg.css';
import '../../css/n/n2epz3bwr.css';
import '../../css/y/yjzwi7bvr.css';
import '../../css/b/bl7xke_5q.css';
import '../../css/o/o8452zrcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dkxfsqvyg"/><path class="n2epz3bwr"/><path class="yjzwi7bvr"/><path class="bl7xke_5q"/><path class="o8452zrcb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mask" /></template>
