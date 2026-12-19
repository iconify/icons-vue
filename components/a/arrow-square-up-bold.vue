<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrx5xxx6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nrx5xxx6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-square-up-bold" /></template>
