<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mp7e44uhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mp7e44uhb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-open-line" /></template>
