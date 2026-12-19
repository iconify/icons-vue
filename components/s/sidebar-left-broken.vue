<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c-gmnvbvz.css';
import '../../css/p/pq9ugkbqu.css';
import '../../css/s/swhxccbhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c-gmnvbvz"/><path class="pq9ugkbqu"/><path class="swhxccbhb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sidebar-left-broken" /></template>
