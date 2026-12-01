<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vmzwcpint.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vmzwcpint"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:semi-trailer-solid" /></template>
