<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i36zn_u8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i36zn_u8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-arrow-up" /></template>
