<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w8l_9vbtk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w8l_9vbtk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-shield" /></template>
