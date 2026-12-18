<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-f1i3fzp.css';
import '../../css/x/xv_igrbuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-f1i3fzp"/><path class="xv_igrbuy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bot-contrast" /></template>
