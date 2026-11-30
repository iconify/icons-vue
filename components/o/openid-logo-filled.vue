<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tvvh-lbsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tvvh-lbsh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openid-logo-filled" /></template>
