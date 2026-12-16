<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/apeibybut.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="apeibybut"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:cursor-record-solid" /></template>
