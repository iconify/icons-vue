<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ip_l82bnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ip_l82bnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:domain-register" /></template>
