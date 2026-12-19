<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vx2-p1bjy.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/o/ob17gsmwh.css';
import '../../css/l/l3z3rr2xs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vx2-p1bjy"/><g class="fj-6xh4wb"><path class="ob17gsmwh"/><path class="l3z3rr2xs"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-add-2-twotone" /></template>
