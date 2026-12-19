<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cx5f05p8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cx5f05p8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-4" /></template>
