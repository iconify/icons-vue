<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yv6_vpwbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yv6_vpwbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-rows-top" /></template>
