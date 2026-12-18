<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/unvkn337p.css';
import '../../css/y/y58lsibug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="unvkn337p"/><path class="y58lsibug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:vision-pro-duo-solid" /></template>
