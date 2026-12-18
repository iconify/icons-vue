<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xuajt05wt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="xuajt05wt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:keyboard-wireless-solid" /></template>
