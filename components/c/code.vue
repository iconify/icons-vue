<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uw21_lrbj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uw21_lrbj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:code" /></template>
