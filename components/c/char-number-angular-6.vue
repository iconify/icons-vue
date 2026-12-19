<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewnssybsb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ewnssybsb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-angular-6" /></template>
