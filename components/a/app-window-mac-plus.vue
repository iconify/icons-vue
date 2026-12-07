<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ht8i-2ban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ht8i-2ban"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:app-window-mac-plus" /></template>
