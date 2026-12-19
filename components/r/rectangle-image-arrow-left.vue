<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mp57mcckb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mp57mcckb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-arrow-left" /></template>
