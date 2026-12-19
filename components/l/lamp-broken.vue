<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gkjaacbio.css';
import '../../css/d/dza1onb6k.css';
import '../../css/s/segu169pg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gkjaacbio"/><path class="dza1onb6k"/><path class="segu169pg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-broken" /></template>
