<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qtam5m1ob.css';
import '../../css/d/dwcqr0xln.css';
import '../../css/z/z6doxxbsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qtam5m1ob"/><path class="dwcqr0xln"/><path class="z6doxxbsx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:logout" /></template>
