<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/g/g-zm7bcuf.css';
import '../../css/b/b1346o5jx.css';
import '../../css/t/tkaijhbsj.css';
import '../../css/g/g7faa2bnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="g-zm7bcuf"/><path class="b1346o5jx"/></g><path class="tkaijhbsj"/><path class="g7faa2bnd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:route-square-duotone" /></template>
