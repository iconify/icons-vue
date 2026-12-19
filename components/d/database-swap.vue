<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmsgaf1zv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmsgaf1zv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:database-swap" /></template>
