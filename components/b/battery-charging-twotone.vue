<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sa_ppxb3l.css';
import '../../css/r/r21ttrcoi.css';
import '../../css/a/awqtkvbqf.css';
import '../../css/y/yr1350itd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sa_ppxb3l"/><path class="r21ttrcoi"/><path class="awqtkvbqf"/><path class="yr1350itd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:battery-charging-twotone" /></template>
