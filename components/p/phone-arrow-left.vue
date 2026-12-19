<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lgtn0_pjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lgtn0_pjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-arrow-left" /></template>
