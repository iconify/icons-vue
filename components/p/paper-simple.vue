<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ltta4_bbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ltta4_bbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:paper-simple" /></template>
