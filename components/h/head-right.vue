<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xegt6jbrm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xegt6jbrm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:head-right" /></template>
