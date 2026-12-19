<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sh0w8cxnh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sh0w8cxnh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-display-settings" /></template>
