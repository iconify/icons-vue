<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j2iy-7_xm.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lsyu_dbev.css';
import '../../css/w/wbjktub-u.css';
import '../../css/v/vzgjllc6q.css';
import '../../css/y/ydsis899y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j2iy-7_xm secondary"/><g class="dt0cm9dhy primary"><path class="lsyu_dbev"/><path class="wbjktub-u"/><path class="vzgjllc6q"/><path class="ydsis899y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-d-duo" /></template>
