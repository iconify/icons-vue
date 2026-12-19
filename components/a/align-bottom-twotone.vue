<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/joz7b5quj.css';
import '../../css/g/gkles7-9j.css';
import '../../css/s/snpzmv6mr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="joz7b5quj"/><path class="gkles7-9j"/><path class="snpzmv6mr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:align-bottom-twotone" /></template>
