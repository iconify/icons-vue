<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8k1nmbtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8k1nmbtm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:reset-2" /></template>
