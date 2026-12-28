<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/np7er2d7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="np7er2d7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:rabbit" /></template>
