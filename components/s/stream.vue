<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ihtetgbui.css';
import '../../css/z/zmde40anv.css';
import '../../css/m/m1a_h-bns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ihtetgbui"/><path class="zmde40anv"/><path class="m1a_h-bns"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:stream" /></template>
