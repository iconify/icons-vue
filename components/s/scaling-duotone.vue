<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lb_mvbbvr.css';
import '../../css/p/pgrmf7kuf.css';
import '../../css/a/ajk4xybwq.css';
import '../../css/b/btolhcbkj.css';
import '../../css/z/zp7ipk37z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lb_mvbbvr"/><path class="pgrmf7kuf"/><path class="ajk4xybwq"/><path class="btolhcbkj"/><path class="zp7ipk37z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scaling-duotone" /></template>
