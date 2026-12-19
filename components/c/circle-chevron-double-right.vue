<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t_35z0_mq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t_35z0_mq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-double-right" /></template>
