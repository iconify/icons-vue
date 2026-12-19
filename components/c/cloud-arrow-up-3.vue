<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n26e_0bao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n26e_0bao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-arrow-up-3" /></template>
