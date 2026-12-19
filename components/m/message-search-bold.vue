<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yxys5hyso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yxys5hyso"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-search-bold" /></template>
