<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hgx0uz1ga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hgx0uz1ga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:vision-pro" /></template>
