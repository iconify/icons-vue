<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/d/d2h0cpn8u.css';
import '../../css/d/djjffpfkt.css';
import '../../css/k/kf55s9joa.css';
import '../../css/l/lalwuobam.css';
import '../../css/y/ybh-fubno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="d2h0cpn8u"/><path class="djjffpfkt"/><path class="kf55s9joa"/><path class="lalwuobam"/><path class="ybh-fubno"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:plug-duotone" /></template>
