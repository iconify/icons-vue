<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iivml9oim.css';
import '../../css/i/inacqfj2o.css';
import '../../css/g/gmlmflb1q.css';
import '../../css/r/rsrhfac5n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iivml9oim"/><path class="inacqfj2o"/><path class="gmlmflb1q"/><path class="rsrhfac5n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:star-slash-broken" /></template>
