<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/deftxhhkl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="deftxhhkl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-user" /></template>
