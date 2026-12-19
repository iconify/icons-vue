<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ng5lajzoi.css';
import '../../css/g/gkgdm6btz.css';
import '../../css/b/bmn2b7kxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ng5lajzoi"/><path class="gkgdm6btz"/><path class="bmn2b7kxf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:next-broken" /></template>
