<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/ab_sk2b7o.css';
import '../../css/u/uwvw-ebbw.css';
import '../../css/w/wr1e08apd.css';
import '../../css/u/ubu85i2zk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ab_sk2b7o"/><path class="uwvw-ebbw"/><path class="wr1e08apd"/><path class="ubu85i2zk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevrons-right-duotone" /></template>
