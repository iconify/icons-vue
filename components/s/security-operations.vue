<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjhx_yb_c.css';
import '../../css/t/tg-2mab5f.css';
import '../../css/o/oi_dgv26o.css';
import '../../css/a/a92qz2b7n.css';
import '../../css/f/fjs06mb9z.css';
import '../../css/w/wasklubzj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mjhx_yb_c"/><path class="tg-2mab5f"/><path class="oi_dgv26o"/><path class="a92qz2b7n"/><path class="fjs06mb9z"/><path class="wasklubzj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="gcp:security-operations" /></template>
