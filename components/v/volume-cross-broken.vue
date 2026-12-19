<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m_oktub4i.css';
import '../../css/t/ttgxykylk.css';
import '../../css/o/oy_umr10b.css';
import '../../css/z/z86i_691m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m_oktub4i"/><path class="ttgxykylk"/><path class="oy_umr10b"/><path class="z86i_691m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-cross-broken" /></template>
