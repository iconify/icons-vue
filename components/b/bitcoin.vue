<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yndwh27jx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yndwh27jx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bitcoin" /></template>
