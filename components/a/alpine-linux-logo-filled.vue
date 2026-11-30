<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vin60cizm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vin60cizm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alpine-linux-logo-filled" /></template>
