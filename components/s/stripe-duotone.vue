<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze79liwrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary ze79liwrt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:stripe-duotone" /></template>
