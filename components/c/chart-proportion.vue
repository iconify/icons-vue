<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k_j2wovxn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k_j2wovxn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-proportion" /></template>
