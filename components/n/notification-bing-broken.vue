<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/g/g0tu8r23r.css';
import '../../css/k/k2z2crbcn.css';
import '../../css/s/soe324bta.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="g0tu8r23r"/><path class="k2z2crbcn"/><path class="soe324bta"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-bing-broken" /></template>
