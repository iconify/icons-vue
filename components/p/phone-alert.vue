<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l05aanmlu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l05aanmlu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-alert" /></template>
