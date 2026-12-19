<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sj6cs1jjw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sj6cs1jjw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-minus" /></template>
