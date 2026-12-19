<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w35lrrb8l.css';
import '../../css/m/mj3y5vv8z.css';
import '../../css/v/v3qsnu8op.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/q/qjs9hgbgk.css';
import '../../css/x/xvanpabic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w35lrrb8l"/><path class="mj3y5vv8z"/><path class="v3qsnu8op"/><g class="n52mgrb1s"><path class="qjs9hgbgk"/><path class="xvanpabic"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:signpost-twotone" /></template>
