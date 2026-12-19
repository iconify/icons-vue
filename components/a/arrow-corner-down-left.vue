<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xd666jbnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xd666jbnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-down-left" /></template>
