<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a2gnoub0c.css';
import '../../css/z/zv7zpcb5p.css';
import '../../css/s/swhxccbhb.css';
import '../../css/y/ymjshcbgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a2gnoub0c"/><path class="zv7zpcb5p"/><path class="swhxccbhb"/><path class="ymjshcbgx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:code-2-broken" /></template>
