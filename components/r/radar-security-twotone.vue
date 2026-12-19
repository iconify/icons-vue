<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/axoimmbrt.css';
import '../../css/o/oh4mirbli.css';
import '../../css/o/o77615sih.css';
import '../../css/r/r05sl3b2b.css';
import '../../css/k/kogwo5buu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="axoimmbrt"/><path class="oh4mirbli"/><path class="o77615sih"/><path class="r05sl3b2b"/><path class="kogwo5buu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:radar-security-twotone" /></template>
