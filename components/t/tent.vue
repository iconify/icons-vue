<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fdth7rb7v.css';
import '../../css/p/pycjkwb9q.css';
import '../../css/z/zyob6jknx.css';
import '../../css/k/k30f9wz4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fdth7rb7v"/><path class="pycjkwb9q"/><path class="zyob6jknx"/><path class="k30f9wz4a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:tent" /></template>
