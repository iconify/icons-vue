<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qg8kjydln.css';
import '../../css/u/uye8u7vum.css';
import '../../css/b/bcs3a2bhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qg8kjydln"/><path class="uye8u7vum"/><path class="bcs3a2bhu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:key-broken" /></template>
