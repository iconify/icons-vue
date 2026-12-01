<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sma8vebru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sma8vebru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layout-sidebar-right-inactive-filled" /></template>
