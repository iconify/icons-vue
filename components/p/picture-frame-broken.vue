<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4sdehbeg.css';
import '../../css/a/ahf7kkb2c.css';
import '../../css/q/qg6ple7st.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4sdehbeg"/><path class="ahf7kkb2c"/><path class="qg6ple7st"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:picture-frame-broken" /></template>
