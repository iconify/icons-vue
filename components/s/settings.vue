<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u3b1xccpd.css';
import '../../css/m/m9ozpjbcc.css';
import '../../css/o/ojr6iklsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u3b1xccpd"/><path class="m9ozpjbcc"/><path class="ojr6iklsz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:settings" /></template>
