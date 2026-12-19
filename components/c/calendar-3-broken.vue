<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/f2vdelbay.css';
import '../../css/b/b41oqkbqv.css';
import '../../css/r/r1zthrb6s.css';
import '../../css/l/lr09uu_we.css';
import '../../css/g/gt2ma3rny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="f2vdelbay"/><path class="b41oqkbqv"/><path class="r1zthrb6s"/><path class="lr09uu_we"/><path class="gt2ma3rny"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:calendar-3-broken" /></template>
