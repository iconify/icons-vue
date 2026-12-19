<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ytady2b_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ytady2b_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-lock" /></template>
