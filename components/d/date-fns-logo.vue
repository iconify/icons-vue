<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hwi-7m8_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hwi-7m8_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:date-fns-logo" /></template>
