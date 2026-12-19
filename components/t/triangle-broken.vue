<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uqaf1ibwn.css';
import '../../css/c/clndewbrl.css';
import '../../css/b/b4jl2ebaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uqaf1ibwn"/><path class="clndewbrl"/><path class="b4jl2ebaz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:triangle-broken" /></template>
