<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d13ihksbp.css';
import '../../css/g/g8ga7hjqg.css';
import '../../css/v/v6fsaibkd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d13ihksbp"/><path class="g8ga7hjqg"/><path class="v6fsaibkd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ram-broken" /></template>
