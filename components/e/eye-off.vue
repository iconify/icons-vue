<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-jhuobdp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-jhuobdp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:eye-off" /></template>
