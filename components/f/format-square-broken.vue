<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gaeevn-cz.css';
import '../../css/i/ikkg-cb0v.css';
import '../../css/y/y27_dibbv.css';
import '../../css/j/j7mfs5mav.css';
import '../../css/e/eo-__s4vg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gaeevn-cz"/><path class="ikkg-cb0v"/><path class="y27_dibbv"/><path class="j7mfs5mav"/><path class="eo-__s4vg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:format-square-broken" /></template>
