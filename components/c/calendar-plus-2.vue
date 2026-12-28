<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yks_ypb-v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yks_ypb-v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:calendar-plus-2" /></template>
