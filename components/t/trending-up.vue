<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yz647rfmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yz647rfmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:trending-up" /></template>
