<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hodyelmpx.css';
import '../../css/f/fwxaodbab.css';
import '../../css/w/w4p1xlb-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hodyelmpx"/><path class="fwxaodbab"/><path class="w4p1xlb-t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:upload" /></template>
