<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/ge1zaoo3d.css';
import '../../css/t/twg3-sb2n.css';
import '../../css/u/unhg2hbxr.css';
import '../../css/d/dq4kpt73c.css';
import '../../css/k/kf3sbbbno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ge1zaoo3d"/><path class="twg3-sb2n"/><path class="unhg2hbxr"/><path class="dq4kpt73c"/><path class="kf3sbbbno"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cloud-download" /></template>
