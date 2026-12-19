<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/q/qjomcnbwj.css';
import '../../css/m/mq-72wbdu.css';
import '../../css/p/poxzp7yng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="qjomcnbwj"/><path class="mq-72wbdu"/><path class="poxzp7yng"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:triangle-company-logos-broken" /></template>
