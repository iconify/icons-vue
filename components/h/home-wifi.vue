<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bt67h6bxf.css';
import '../../css/s/swu8bx9ch.css';
import '../../css/q/qw6bvnbfc.css';
import '../../css/r/r7yeg6bug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bt67h6bxf"/><path class="swu8bx9ch"/><path class="qw6bvnbfc"/><path class="r7yeg6bug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:home-wifi" /></template>
