<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/me6699b_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="me6699b_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:inbox" /></template>
