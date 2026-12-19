<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vc9t36ika.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vc9t36ika"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-round" /></template>
