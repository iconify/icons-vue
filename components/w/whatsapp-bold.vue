<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k3b7utbok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k3b7utbok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:whatsapp-bold" /></template>
