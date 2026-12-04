<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dq6vrsc3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dq6vrsc3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-g-solid" /></template>
