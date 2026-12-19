<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ymenwd7km.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ymenwd7km"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shadows" /></template>
