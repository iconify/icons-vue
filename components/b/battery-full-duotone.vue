<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rsxfj4bau.css';
import '../../css/y/ypi1wdblt.css';
import '../../css/b/bneg8hbuh.css';
import '../../css/m/mhemkvj0k.css';
import '../../css/m/mi7pnccmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rsxfj4bau"/><path class="ypi1wdblt"/><path class="bneg8hbuh"/><path class="mhemkvj0k"/><path class="mi7pnccmc"/><path class="rsxfj4bau"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:battery-full-duotone" /></template>
