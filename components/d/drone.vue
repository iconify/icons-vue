<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/moth4cc6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="moth4cc6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:drone" /></template>
