<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/t/t6zzb_b-j.css';
import '../../css/p/p9exsybfb.css';
import '../../css/m/m3nhy7y0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="t6zzb_b-j wm-shadow"/><path class="p9exsybfb wm-shadow"/><path class="m3nhy7y0m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:playground" /></template>
