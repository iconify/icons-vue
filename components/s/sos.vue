<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wwdzc7htl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wwdzc7htl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sos" /></template>
