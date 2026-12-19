<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/toxi_cqzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="toxi_cqzm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-cw-2" /></template>
