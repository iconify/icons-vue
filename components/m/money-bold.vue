<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x66tr2bqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x66tr2bqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:money-bold" /></template>
