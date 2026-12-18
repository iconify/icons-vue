<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ip2xqcbyg.css';
import '../../css/k/kd2bmubfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ip2xqcbyg"/><path class="kd2bmubfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-scale-solid" /></template>
