<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vsekr-91b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vsekr-91b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-circle-bold" /></template>
