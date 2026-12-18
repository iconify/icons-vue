<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1dk92bgj.css';
import '../../css/b/bb15qcz2p.css';
import '../../css/g/ga96xlbjk.css';
import '../../css/y/ydamyjurx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b1dk92bgj"/><path class="bb15qcz2p"/><path class="ga96xlbjk"/><path class="ydamyjurx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:webcam" /></template>
