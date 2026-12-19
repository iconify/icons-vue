<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/up4bxbb_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="up4bxbb_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-minus" /></template>
