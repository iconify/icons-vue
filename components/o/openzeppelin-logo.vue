<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_s_j-bhj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_s_j-bhj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openzeppelin-logo" /></template>
