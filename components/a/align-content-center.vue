<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nqjhxmblx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nqjhxmblx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-content-center" /></template>
