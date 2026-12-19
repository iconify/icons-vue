<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f1gyeytji.css';
import '../../css/k/k955bab8b.css';
import '../../css/b/bpzs1c1st.css';
import '../../css/z/zfhvl7bwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path pathLength="100" class="f1gyeytji"/><path class="k955bab8b"/><path class="bpzs1c1st"/><path class="zfhvl7bwy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hourglass-broken" /></template>
