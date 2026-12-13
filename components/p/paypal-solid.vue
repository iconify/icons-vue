<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y76bq2bns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y76bq2bns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:paypal-solid" /></template>
