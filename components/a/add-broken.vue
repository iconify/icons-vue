<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f__nic5ty.css';
import '../../css/b/b4455mb5o.css';
import '../../css/a/aqm07gbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f__nic5ty"/><path class="b4455mb5o"/><path class="aqm07gbzy"/><path class="f__nic5ty"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:add-broken" /></template>
