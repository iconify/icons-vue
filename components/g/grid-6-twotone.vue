<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/y/y9nkhoutd.css';
import '../../css/i/iz3pi5sah.css';
import '../../css/b/b9gr-i1gv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><g class="n52mgrb1s"><path class="y9nkhoutd"/><path class="iz3pi5sah"/><path class="b9gr-i1gv"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:grid-6-twotone" /></template>
