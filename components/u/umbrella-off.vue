<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k5wwfjjgy.css';
import '../../css/x/xhoh5ub6f.css';
import '../../css/g/gqmxlpbiu.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/f/f960nwbew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="k5wwfjjgy"/><path class="xhoh5ub6f"/><path class="gqmxlpbiu"/><path class="sxs-rfblv"/><path class="f960nwbew"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:umbrella-off" /></template>
