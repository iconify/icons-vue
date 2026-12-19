<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/upbek-yiw.css';
import '../../css/s/s0nimabca.css';
import '../../css/k/k6-f20biu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="upbek-yiw"/><path class="s0nimabca"/><path class="k6-f20biu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sidebar-right-broken" /></template>
