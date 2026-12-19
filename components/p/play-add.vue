<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/ciyv5-mdf.css';
import '../../css/e/ee7k38byb.css';
import '../../css/g/gjytu_k-s.css';
import '../../css/p/py0n0lbhr.css';
import '../../css/g/gb97g28mf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ciyv5-mdf"/><path class="ee7k38byb"/><path class="gjytu_k-s"/><path class="py0n0lbhr"/><path class="gb97g28mf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:play-add" /></template>
