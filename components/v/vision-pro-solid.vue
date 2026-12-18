<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g5w6v93pi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g5w6v93pi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:vision-pro-solid" /></template>
