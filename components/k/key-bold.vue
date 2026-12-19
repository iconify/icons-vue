<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xaj-zfcab.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xaj-zfcab"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:key-bold" /></template>
