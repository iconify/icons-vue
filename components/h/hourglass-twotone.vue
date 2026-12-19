<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hf46oxbcu.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/k/k955bab8b.css';
import '../../css/b/bpzs1c1st.css';
import '../../css/z/zfhvl7bwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hf46oxbcu"/><g class="n52mgrb1s"><path class="k955bab8b"/><path class="bpzs1c1st"/><path class="zfhvl7bwy"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hourglass-twotone" /></template>
