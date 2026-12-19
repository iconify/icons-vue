<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ies8eee4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ies8eee4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:confirm-s" /></template>
