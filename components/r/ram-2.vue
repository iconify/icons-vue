<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p6wa3hbsn.css';
import '../../css/g/g8ga7hjqg.css';
import '../../css/g/gtwzobgua.css';
import '../../css/l/lll41t_iz.css';
import '../../css/y/y5s0m6bdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p6wa3hbsn"/><path class="g8ga7hjqg"/><path class="gtwzobgua"/><path class="lll41t_iz"/><path class="y5s0m6bdt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ram-2" /></template>
