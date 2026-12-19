<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tg_io89_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tg_io89_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-cross-2" /></template>
