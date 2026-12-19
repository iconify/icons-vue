<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ktvh_3iqv.css';
import '../../css/m/m5ltzwp1j.css';
import '../../css/y/yog1aeq-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ktvh_3iqv"/><path class="m5ltzwp1j"/><path class="yog1aeq-u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:crown-2-twotone" /></template>
