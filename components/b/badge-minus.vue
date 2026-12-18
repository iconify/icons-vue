<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uhhkgejxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uhhkgejxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:badge-minus" /></template>
