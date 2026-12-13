<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kg2njmb_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kg2njmb_q primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:kubernetes-duotone" /></template>
