<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j2iy-7_xm.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lsyu_dbev.css';
import '../../css/y/yqin_fv1h.css';
import '../../css/c/cw2ofabze.css';
import '../../css/y/yi7mi8bde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j2iy-7_xm secondary"/><g class="dt0cm9dhy primary"><path class="lsyu_dbev"/><path class="yqin_fv1h"/><path class="cw2ofabze"/><path class="yi7mi8bde"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-h-duo" /></template>
