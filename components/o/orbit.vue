<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qxm0_3ktd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qxm0_3ktd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:orbit" /></template>
