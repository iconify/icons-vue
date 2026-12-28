<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vq0ezxl8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vq0ezxl8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:zabbix-wordmark" /></template>
