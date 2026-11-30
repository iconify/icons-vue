<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ufi2f0_ka.css';
import '../../css/a/a3hbecbxx.css';
import '../../css/d/d_sts8kwb.css';
import '../../css/t/tzkuq4bgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ufi2f0_ka"/><path class="a3hbecbxx"/><path class="d_sts8kwb"/><path class="tzkuq4bgt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle-arrow-out-down-left-duotone" /></template>
