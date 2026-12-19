<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q1gvnkeuc.css';
import '../../css/s/sphtaub1i.css';
import '../../css/s/spukp17pr.css';
import '../../css/h/h2h8ltbrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q1gvnkeuc"/><path class="sphtaub1i"/><path class="spukp17pr"/><path class="h2h8ltbrw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-tick" /></template>
