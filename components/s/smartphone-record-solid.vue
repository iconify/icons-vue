<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w2oqcbcbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w2oqcbcbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:smartphone-record-solid" /></template>
