<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l6i5gi66u.css';
import '../../css/m/mhuch2y1h.css';
import '../../css/u/uvukslrpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l6i5gi66u"/><path class="mhuch2y1h"/><path class="uvukslrpe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:aave-aave-broken" /></template>
