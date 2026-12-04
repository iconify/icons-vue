<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n7_d_bbbl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n7_d_bbbl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-c-solid" /></template>
