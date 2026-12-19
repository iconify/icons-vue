<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l__5p_b8i.css';
import '../../css/j/j5535tb8b.css';
import '../../css/r/rj4adxb9v.css';
import '../../css/t/tc6gc4nma.css';
import '../../css/d/dlxyg76jk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l__5p_b8i"/><path class="j5535tb8b"/><path class="rj4adxb9v"/><path class="tc6gc4nma"/><path class="dlxyg76jk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-inbox-broken" /></template>
