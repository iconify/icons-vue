<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xw-hb4itw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xw-hb4itw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:diamond-plus-solid" /></template>
