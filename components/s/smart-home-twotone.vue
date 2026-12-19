<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_sq-m28l.css';
import '../../css/d/d0d6oeb0u.css';
import '../../css/s/s_xrrabsf.css';
import '../../css/i/i4p91xdcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_sq-m28l"/><path class="d0d6oeb0u"/><path class="s_xrrabsf"/><path class="i4p91xdcw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:smart-home-twotone" /></template>
