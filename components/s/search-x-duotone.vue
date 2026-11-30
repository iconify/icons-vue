<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ik_uxnbab.css';
import '../../css/l/lhn1occcp.css';
import '../../css/r/rq3kv2xzk.css';
import '../../css/d/d-86gqbxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ik_uxnbab"/><path class="lhn1occcp"/><path class="rq3kv2xzk"/><path class="ik_uxnbab"/><path class="d-86gqbxp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:search-x-duotone" /></template>
