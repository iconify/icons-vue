<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lnmy3ubve.css';
import '../../css/q/qk5q1is5o.css';
import '../../css/d/dv6re0b-t.css';
import '../../css/f/f0jxnpbln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lnmy3ubve"/><path class="qk5q1is5o"/><path class="dv6re0b-t"/><path class="f0jxnpbln"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:add-square-broken" /></template>
