<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gp7nbsbue.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/j/jxcpx0bqw.css';
import '../../css/s/s5knvpbpr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gp7nbsbue"/><g class="n52mgrb1s"><path class="jxcpx0bqw"/><path class="s5knvpbpr"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:logout-2-twotone" /></template>
