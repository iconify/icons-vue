<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipemjya1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ipemjya1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wallet-4-line-up" /></template>
