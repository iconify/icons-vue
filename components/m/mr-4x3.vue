<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mftew__1g.css';
import '../../css/x/xb48rekej.css';
import '../../css/y/yd61io_pq.css';
import '../../css/q/qa1fozq3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="mftew__1g"/><path class="xb48rekej"/><path class="yd61io_pq"/><path class="qa1fozq3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:mr-4x3" /></template>
