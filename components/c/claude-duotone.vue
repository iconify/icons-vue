<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwt5b3bkk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary vwt5b3bkk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:claude-duotone" /></template>
