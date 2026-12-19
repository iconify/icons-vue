<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwrrw-rtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lwrrw-rtm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-double-left" /></template>
