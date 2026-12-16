<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zgo662mkh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zgo662mkh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:calendar-record-solid" /></template>
