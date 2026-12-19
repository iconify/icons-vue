<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d6jc_y31t.css';
import '../../css/c/clndewbrl.css';
import '../../css/b/b4jl2ebaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d6jc_y31t"/><path class="clndewbrl"/><path class="b4jl2ebaz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:triangle" /></template>
