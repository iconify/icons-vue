<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wssn1ma5s.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bsyas4bkz.css';
import '../../css/r/rvw7kybgw.css';
import '../../css/m/m6zw-fbmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary wssn1ma5s"/><g class="dt0cm9dhy primary"><path class="bsyas4bkz"/><path class="rvw7kybgw"/><path class="m6zw-fbmd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:lunar-node-duo" /></template>
