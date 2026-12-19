<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hyf70nbdk.css';
import '../../css/j/j4xod9b6y.css';
import '../../css/n/nowwtabic.css';
import '../../css/i/iyiyueukn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hyf70nbdk"/><path class="j4xod9b6y"/><path class="nowwtabic"/><path class="iyiyueukn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-add-broken" /></template>
