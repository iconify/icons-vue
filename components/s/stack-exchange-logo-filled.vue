<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uucazzbtt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uucazzbtt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stack-exchange-logo-filled" /></template>
